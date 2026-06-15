# Delta Fast Clone Technical Spec

## Summary

Delta Fast Clone enables frozen Lakehouse/Delta source tables to be copied to object-storage-backed Delta sinks through direct binary copy when the copy job explicitly opts in with `EnableDeltaFastClone`.

The latest design is timestamp-native: Fast Clone uses trusted file `LastModified` semantics to determine the copy set for both data files and Delta log artifacts. It does not use Delta SDK snapshot listing to decide which data files to copy.

The feature has two modes:

```text
Initial load:
  Copy job orchestration passes modifiedDatetimeStart and modifiedDatetimeEnd for this iteration.
  Sink is expected to be empty.
  Runtime copies the full physical Delta table in the requested time window.

Incremental load:
  Copy job orchestration passes modifiedDatetimeStart and modifiedDatetimeEnd for this iteration.
  Sink is expected to already contain the prior baseline.
  Runtime copies files whose trusted LastModified is in the requested time window.
```

For both modes, data files are copied to final sink paths. Top-level Delta log artifacts are copied to run-scoped temporary paths under the target `_delta_log` directory and are published to canonical `_delta_log` only after the main copy succeeds.

The core design goal is to preserve file-native direct-binary-copy performance while preventing incomplete Delta log exposure.

## Goals

- Support fast file-to-file cloning for Delta/Lakehouse scenarios.
- Use trusted file `LastModified` as the source of truth for Fast Clone range selection.
- Support both initial load and incremental load through one contract.
- Preserve direct binary copy behavior for data files and Delta log artifacts.
- Avoid deserialization, schema transformation, or sink-side Delta log generation.
- Avoid Delta SDK snapshot file listing for Fast Clone copy-set selection.
- Ensure canonical `_delta_log` artifacts are published only after the main copy task succeeds.
- Preserve source `_last_checkpoint` for query/open performance on a best-effort basis when checkpoint publication in the current run has not failed.
- Fail fast in copy runtime when `EnableDeltaFastClone` is enabled but direct binary copy requirements are not met.
- Keep post-copy implementation storage-oriented and lightweight.

## Non-Goals

- Do not use `snapshot.GetFiles()` or Delta SDK snapshot listing to determine the Fast Clone data-file copy set.
- Do not parse Delta transaction actions to determine which data files to copy.
- Do not generate new Delta commit files at the sink.
- Do not synthesize or rewrite Delta log content.
- Do not synthesize or rewrite `_last_checkpoint.size`.
- Do not validate source Delta table semantic correctness; the source table is assumed valid before Fast Clone starts.
- Do not validate full Delta semantic correctness during post-copy.
- Do not add a new connector API only for listing-order optimization.
- Do not rely on connector-specific object-listing order for correctness.
- Do not let transfer service evaluate copy runtime direct-binary-copy feasibility.
- Do not silently fall back to legacy Delta sink log generation when the user explicitly opted into Delta Fast Clone.

## Contract

Fast Clone depends on these explicit contract assumptions:

```text
1. The source Delta table is valid before the clone begins; runtime assumes this and does not validate source Delta semantics.
2. The source Delta table is frozen for the duration of the clone.
3. File LastModified can be trusted to identify the Fast Clone range.
4. Client-supplied modifiedDatetimeStart and modifiedDatetimeEnd values are UTC-normalized instants.
5. Connector-populated file LastModified values exposed to runtime navigation represent UTC last-modified instants.
6. The LastModified contract applies to both data files and _delta_log artifacts.
7. Existing Parquet data files are immutable in normal Delta Lake operation.
8. Delta Lake transaction logs are append-only.
9. DELETE, UPDATE, and MERGE operations produce replacement data files and append new log commits instead of mutating old Parquet files in place.
10. For incremental load, the sink already contains the previous baseline.
11. For initial load, the sink is expected to be empty or to have no existing clone baseline.
12. The sink Delta table or prefix is exclusive to this Fast Clone operation during main copy and post-copy; no other workload may write to it.
13. Sinks are ADLS Gen2 or S3. For S3 sinks, the execution identity has delete permission for temp artifact cleanup.
14. Cross-machine copy is enabled for the Fast Clone copy job.
```

This contract intentionally makes the file system the range-selection authority for Fast Clone. Delta semantics explain why the model is safe: changed table state is represented by new or changed physical files, and trusted `LastModified` identifies those files.

Modified-time comparisons are instant comparisons. They must not depend on the local timezone of the runtime worker, source service, or sink service.

### Client / Copy Job Orchestration Contract

Copy job orchestration is the client of the Fast Clone contract. It owns the user-facing opt-in and load-mode inputs, but it does not own runtime feasibility validation.

| Field or condition | Client responsibility | Runtime/service interpretation |
|--------------------|-----------------------|--------------------------------|
| `EnableDeltaFastClone` | Set `activity.typeProperties.EnableDeltaFastClone` to `true` only when the user explicitly selects Fast Clone. Omit or set `false` for legacy behavior. | This is the canonical Fast Clone gate after conversion into runtime `rule` properties. |
| `modifiedDatetimeStart` | Pass a UTC-normalized lower bound for every Fast Clone iteration. | Runtime uses it as the native modified-time lower bound for source file enumeration. |
| `modifiedDatetimeEnd` | Pass a UTC-normalized upper bound for every Fast Clone iteration. | Runtime uses it as the native modified-time upper bound for source file enumeration. |
| Source and sink format | Author scenarios that resolve to Delta source and Delta sink formats. | Runtime fails fast if either side is not Delta when Fast Clone is enabled. |
| Supported sink type | Author only ADLS Gen2 or S3 Delta sinks for Fast Clone. | Other sink types are outside the supported Fast Clone contract. |
| S3 delete permission | Ensure the S3 execution identity can delete temp artifacts under the sink prefix. | S3 publication uses copy-to-final plus delete-temp semantics; cleanup must be able to remove temp keys. |
| Direct binary copy feasibility | Do not pre-validate in orchestration or transfer service. | Runtime is the authority and fails fast if direct binary copy is unavailable. |
| Cross-machine enablement | Enable cross-machine copy when selecting Fast Clone. | Fast Clone depends on cross-machine direct binary copy behavior for scalable file-native transfer. |
| Initial-load sink precondition | Use only when the sink has no existing Delta table baseline for this clone. | Runtime does not synthesize or verify a baseline; it copies the full physical source table. |
| Incremental-load sink precondition | Use only when the sink already contains the previous successful Fast Clone baseline. | Runtime copies files in the trusted modified-time range onto that existing baseline. |
| Sink exclusivity precondition | Ensure no other workload, copy job, or external process writes to the same sink table or prefix during main copy and post-copy. | Runtime may detect conflicting canonical Delta log artifacts, but concurrent writers are outside the supported contract. |
| Source validity precondition | Ensure the source Delta table is already valid before Fast Clone starts. | Runtime validates source format metadata, not Delta transaction semantic correctness. |

The sink precondition rows describe what orchestration must know before selecting the mode. They are not additional payload fields. Runtime does not choose the iteration boundary; copy job orchestration must supply the correct UTC-normalized `modifiedDatetimeStart` and `modifiedDatetimeEnd` values for each iteration.

Payload shape:

```text
Trident / authoring payload:
  activity.typeProperties.EnableDeltaFastClone = true
  activity.typeProperties.source = ... including modifiedDatetimeStart and modifiedDatetimeEnd as UTC instants
  activity.typeProperties.sink = ...

Runtime / transfer service payload:
  rule.EnableDeltaFastClone = true
  source.read = ... including modifiedDatetimeStart and modifiedDatetimeEnd as UTC instants
  sink = ...
```

The authoring-to-runtime conversion copies activity type properties other than `source` and `sink` into runtime `rule` properties. Therefore `activity.typeProperties.EnableDeltaFastClone` becomes `rule.EnableDeltaFastClone`.

Internal source read and sink write `EnableDeltaFastClone` properties are derived markers used by runtime stages. They are not the public client gate. A payload that only stamps sink write properties without `rule.EnableDeltaFastClone` must not enable Fast Clone behavior.

## Scope

The feature applies to copy jobs that explicitly set `EnableDeltaFastClone`, enable cross-machine copy, and satisfy runtime direct binary copy semantics.

Primary scenario:

```text
Lakehouse / Delta source
-> ADLS Gen2 or S3 Delta sink
```

Fast Clone supports ADLS Gen2 and S3 sinks. Other sink types are outside the supported contract for this feature.

For Lakehouse Delta Fast Clone, payload translation must keep the resolved linked service on the `Lakehouse` connector path while source and sink resolve to Delta formats. If `useLakeHouseTableConnector` is present in Lakehouse type properties, Fast Clone suppresses the `LakehouseTable` connector switch because the runtime path depends on direct binary copy over Delta-format payloads.

Supported Fast Clone modes:

```text
Initial load:
  modifiedDatetimeStart and modifiedDatetimeEnd present
  expected behavior: copy the full physical source table selected by the trusted LastModified window into a sink with no existing clone baseline

Incremental load:
  modifiedDatetimeStart and modifiedDatetimeEnd present
  expected behavior: copy only source table files in the trusted LastModified window onto the existing sink baseline
```

## High-Level Flow

```text
Main copy:
- Validate EnableDeltaFastClone feasibility in runtime.
- Fail before copy starts if direct binary copy requirements are not met.
- Determine initial or incremental mode from modifiedDatetimeStart presence.
- Enumerate source files using native file listing and modified-time filters.
- Copy data files to canonical/final sink paths.
- Copy top-level Delta log artifacts to _delta_log/.tmp/<runId>/.

Post-copy:
- Runs only after main copy succeeds.
- Enumerates staged Delta log artifacts on the sink.
- Treats missing temp root, or a temp root with no publishable Delta log artifacts, as a successful no-op.
- Orders artifacts by safe Delta publication order.
- Publishes JSON commit artifacts to canonical _delta_log; JSON commit publication failure is fatal.
- Best-effort publishes checkpoint artifacts; checkpoint publication failure is tolerated and logged.
- Best-effort publishes _last_checkpoint last only when checkpoint publication has not failed in the current run.
```

Example path rewrite:

```text
source: _delta_log/00000000000000000010.json
temp:   _delta_log/.tmp/<runId>/00000000000000000010.json
final:  _delta_log/00000000000000000010.json
```

## Flow Diagrams

### End-To-End Workflow

```mermaid
flowchart TD
    UI[UI opt-in: EnableDeltaFastClone] --> O[Copy job orchestration]
    O --> A[CopyPayloadBuilder builds workflow]
    A --> B[Main copy/import sub-job]
    A --> C[Post-copy sub-job]
    A --> D[Cleanup sub-job if configured]

    B --> V{Runtime direct binary copy feasible?}
    V -->|No and opted in| X[Fail fast]
    V -->|Yes| M{Sink has prior baseline?}
    M -->|No| I[Initial load: native bounded full-table listing]
    M -->|Yes| N[Incremental load: native bounded LastModified listing]
    I --> W[Write data files final and log artifacts temp]
    N --> W
    W -->|completed| C
    B -->|failed or canceled| E[Skip post-copy]

    C -->|completed| F[Workflow reaches terminal state]
    C -->|failed or canceled| F
    E --> F

    F --> D
    D --> G[Cleanup temp artifacts]
```

### Ownership Boundaries

```mermaid
flowchart TD
    A[UI toggle EnableDeltaFastClone] --> B[Copy job orchestration]
    B --> C[Payload includes opt-in and UTC time window]
    C --> D[Transfer service]
    D --> E[Workflow stages]
    E --> F[Copy runtime]
    F --> G{Direct binary copy feasible?}
    G -->|No| H[Fail fast]
    G -->|Yes| I{Initial or incremental?}
    I --> J[Native file listing]
    J --> K[Temp Delta log staging and post-copy publish]
```

Responsibilities:

```text
UI/copy orchestration:
- Owns the user-facing opt-in toggle.
- Default is unchecked.
- Passes `EnableDeltaFastClone` in activity type properties when enabled.
- Passes `modifiedDatetimeStart` and `modifiedDatetimeEnd` as UTC-normalized instants for every Fast Clone iteration.
- Uses initial load only when the sink has no previous clone baseline; runtime copies the full physical source table selected by the trusted time window.
- Uses incremental load only when the sink already has the previous clone baseline; runtime copies files in the trusted time window onto that baseline.
- Enables cross-machine copy for Fast Clone jobs.
- Ensures the sink table or prefix is not written by any other workload during main copy and post-copy.
- Ensures S3 sinks grant delete permission for temp artifact cleanup.
- Does not evaluate direct binary copy feasibility.

Payload conversion:
- Extracts `source` and `sink` from activity type properties.
- Copies other activity type properties, including `EnableDeltaFastClone`, into runtime `rule` properties.
- Preserves `EnableDeltaFastClone` as service/runtime rule metadata rather than a top-level payload property.

Transfer service:
- Checks/passes only service-owned opt-in metadata from runtime `rule` properties.
- Stamps sink write intent markers for main copy payloads when `rule.EnableDeltaFastClone` is true.
- Does not reference copy runtime or evaluate direct binary copy feasibility.
- Builds main copy, post-copy, and cleanup workflow stages.

Copy runtime:
- Evaluates whether direct binary copy can be used.
- Stamps source read intent before source partition stages are built.
- Consumes the client-supplied modified-time window during source enumeration.
- Uses native file listing and modified-time filters for Fast Clone copy-set selection.
- Fails fast when EnableDeltaFastClone is true and feasibility checks fail.
- Enables temp Delta log write/publish only after validation passes.
```

### Main Copy Path Rewrite

```mermaid
flowchart LR
    A[Native source listing item] --> B[FileItemInfo.Path]
    B --> C[TransferStream.RawNavigatedName]
    C --> D{Is top-level _delta_log artifact?}

    D -->|No| E[Keep TransferStream.Name]
    D -->|Yes| F[Rewrite TransferStream.Name]

    F --> G[_delta_log/.tmp/runId/artifact]
    E --> H[Final sink data path]

    G --> I[MultipartWriteSink.CreateWriteAsync]
    H --> I
    I --> J[Sink object/file written]
```

### Post-Copy Publication

```mermaid
flowchart TD
    A[List _delta_log/.tmp/runId artifacts] --> B[Filter known Delta log artifact names]
    B --> Z{Any publishable artifact?}
    Z -->|No| I[Post-copy complete]
    Z -->|Yes| C[Classify artifact kind]
    C --> D[Sort in memory]

    D --> E[Publish JSON commits by version ascending]
    E --> F[Best-effort publish checkpoint parquet files]
    F --> G{Checkpoint publication failed?}

    E --> H[Canonical commit log published]
    F --> H
    G -->|No| L[Best-effort publish _last_checkpoint]
    G -->|Yes| S[Skip hint]

    L --> I[Post-copy complete]
    S --> I
    H --> I
```

### Failure Semantics

```mermaid
stateDiagram-v2
    [*] --> MainCopy

    MainCopy --> Terminal: fast clone opted in but validation fails

    MainCopy --> PostCopy: success
    MainCopy --> Cleanup: failure/cancel

    PostCopy --> Cleanup: success
    PostCopy --> Cleanup: failure/cancel

    Cleanup --> Terminal

    state PostCopy {
        [*] --> ListStagedArtifacts
        ListStagedArtifacts --> [*]: missing temp root or no publishable artifacts
        ListStagedArtifacts --> PublishJsonCommits: artifacts found
        PublishJsonCommits --> PublishCheckpoints
        PublishCheckpoints --> PublishLastCheckpoint: checkpoint publication did not fail
        PublishCheckpoints --> [*]: checkpoint publication failed or hint absent
        PublishLastCheckpoint --> [*]
    }

    note right of ListStagedArtifacts
      Missing or empty staged artifacts
      are successful no-ops.
    end note

    note right of PublishJsonCommits
      JSON commit publication is required.
      Failure fails post-copy.
    end note

    note right of PublishCheckpoints
      Checkpoint publication is best-effort.
      Failure is logged and tolerated.
    end note

    note right of PublishLastCheckpoint
      _last_checkpoint publication is best-effort.
      Failure is logged and tolerated.
    end note
```

Fail-fast validation runs before the main copy writes sink data. When `EnableDeltaFastClone` is enabled, runtime must not downgrade to non-binary copy or legacy Delta log generation. A validation failure is a user-visible copy failure.

## Design Decisions

### Native File Semantics Own Fast Clone Listing

Decision:

```text
Fast Clone uses native file listing and trusted LastModified filtering to determine the copy set.
```

For initial load:

```text
modifiedDatetimeStart and modifiedDatetimeEnd present
-> copy the full physical table root selected by the trusted LastModified window
```

For incremental load:

```text
modifiedDatetimeStart and modifiedDatetimeEnd present
-> copy files whose LastModified is within the requested clone window
```

Rationale:

- The Fast Clone contract says `LastModified` reliably identifies files in the client-supplied clone window.
- Delta Lake transaction logs are append-only.
- Existing Parquet files are normally immutable.
- DELETE/UPDATE/MERGE writes replacement Parquet files and appends commit JSON instead of mutating old files in place.
- Therefore the physical changed-file set inside the requested window is the right copy set for Fast Clone.
- `snapshot.GetFiles()` returns the active files for a Delta table snapshot, not the timestamp-bounded changed-file set.

Impact:

- Fast Clone source partition enumeration must not call Delta SDK snapshot listing to determine data files.
- The same native listing model applies to data files and `_delta_log` artifacts.
- Runtime can reuse existing connector modified-time filtering instead of adding Delta-version selection logic.

### Initial Load Targets An Empty Sink Baseline

Decision:

```text
Initial load is selected by orchestration when the sink has no previous clone baseline.
modifiedDatetimeStart and modifiedDatetimeEnd are still supplied to bound source enumeration.
```

Rationale:

- Initial load targets an empty sink.
- An empty sink has no prior baseline, so timestamp-bounded incremental copy would be incomplete.
- A full physical table copy is the correct file-native behavior for first load.

Runtime validation:

```text
EnableDeltaFastClone true, valid time window, and no prior sink baseline expected by orchestration
-> valid initial-load mode
```

The time window is still required. Initial load differs from incremental load by sink baseline state, not by omitting the modified-time bounds.

### Incremental Load Targets An Existing Sink Baseline

Decision:

```text
Incremental load is selected by orchestration when the sink already contains the previous successful clone baseline.
modifiedDatetimeStart and modifiedDatetimeEnd bound the files to copy onto that baseline.
```

Rationale:

- The sink is expected to contain all files/log artifacts from the prior baseline.
- The incremental run only needs to move new or changed physical files.
- New Delta commits and replacement Parquet files are represented by files whose trusted `LastModified` falls in the clone range.

Runtime behavior:

```text
Use existing native modified-time filtering.
Do not translate modifiedDatetimeStart or modifiedDatetimeEnd into Delta log versions.
Do not use snapshotVersion as the time-window upper bound.
Do not select log artifacts by Delta checkpoint reconstruction windows.
```

### Delta SDK Snapshot Listing Is Not Used For Fast Clone Copy Set

Decision:

```text
Do not use Delta SDK snapshot.GetFiles() to list Fast Clone source files.
```

Why `snapshot.GetFiles()` is wrong for incremental Fast Clone:

```text
snapshot.GetFiles()
-> all active files in the selected/latest Delta snapshot

Fast Clone incremental copy needs
-> all physical files changed within the requested modifiedDatetimeStart/modifiedDatetimeEnd window
```

These sets are not equivalent. `snapshot.GetFiles()` may include many unchanged active files and may omit physical log/history context that is important to file-level replication.

Delta SDK can still be used by non-Fast-Clone Delta paths, but Fast Clone copy-set selection is file-native.

### Main Copy Owns Copying Delta Log Files

Decision:

```text
Main copy copies both data files and Delta log artifacts.
```

Trade-off:

- Option A: Exclude `_delta_log` from main copy and let post-copy copy logs.
- Option B: Let main copy copy `_delta_log` artifacts to temp paths.

Chosen: Option B.

Rationale:

- Preserves direct binary copy and cross-machine performance.
- Avoids a slow single-node post-copy log-copy path.
- Keeps post-copy focused on lightweight publication/finalization.
- Main copy already has the file enumeration and transfer machinery.

Impact:

- Main copy needs a path rewrite for top-level `_delta_log` artifacts.
- Data files remain unchanged and continue writing to final paths.
- Delta log artifacts are written under `_delta_log/.tmp/<runId>/`.
- Path rewrite is enabled only after runtime validates explicit fast-clone opt-in and direct binary copy feasibility.

### Feature Opt-In And Runtime Fail Fast

Decision:

```text
EnableDeltaFastClone is the explicit feature gate.
Runtime fails fast when the gate is enabled but direct binary copy requirements are not met.
```

Required runtime checks:

```text
- source format is Delta
- sink format is Delta
- pipeline can use direct binary copy
```

Runtime validates format shape and direct-binary-copy feasibility. It does not validate source Delta table semantic correctness; source validity is a caller precondition.

Load-mode classification:

```text
- sink has no previous clone baseline: initial load
- sink already has previous successful clone baseline: incremental load
```

Behavior:

```text
EnableDeltaFastClone missing/false
-> legacy copy and Delta post-copy behavior

EnableDeltaFastClone true and all runtime checks pass
-> stage Delta log artifacts under _delta_log/.tmp/<runId>/ and publish in post-copy

EnableDeltaFastClone true and any runtime check fails
-> fail before copy starts; no fallback to legacy Delta log generation
```

Invalid or non-enabling payloads:

```text
EnableDeltaFastClone exists only as a top-level payload property
-> not the canonical service/runtime gate; clients must set it in authoring typeProperties or runtime rule properties

EnableDeltaFastClone exists only on sink write properties
-> internal marker only; does not enable the runtime gate

EnableDeltaFastClone true and source or sink format is not Delta
-> fail fast before copy starts

EnableDeltaFastClone true and direct binary copy is unavailable
-> fail fast before copy starts
```

Rationale:

- The toggle is a user request for fast clone semantics, not a best-effort optimization.
- Falling back can copy data through a different path than the user selected.
- Failing before sink writes avoids partial table state and makes configuration issues actionable.
- Keeping feasibility checks in runtime preserves the service/runtime boundary.

### Modified Time Window Ownership

Decision:

```text
Copy job orchestration owns modifiedDatetimeStart and modifiedDatetimeEnd values for every Fast Clone iteration.
Runtime consumes the supplied values through native modified-time filtering.
```

Client contract:

```text
Initial load:
  provide modifiedDatetimeStart and modifiedDatetimeEnd as UTC instants
  target an empty sink
  runtime copies the full physical source table selected by that window

Incremental load:
  provide modifiedDatetimeStart and modifiedDatetimeEnd as UTC instants
  target a sink that already contains the previous baseline
  runtime copies files in the trusted LastModified window onto that baseline
```

Rationale:

- Orchestration has the job-level context needed to decide initial versus incremental run.
- Orchestration is the only layer that knows the iteration sequence and the correct clone time window.
- Runtime should not infer or mutate the time window.
- Existing binary source listing already supports modified-time filtering.

Runtime interpretation:

```text
modifiedDatetimeStart and modifiedDatetimeEnd present, sink has no prior baseline
-> initial load; copy the full physical table selected by the time window

modifiedDatetimeStart and modifiedDatetimeEnd present, sink has prior baseline
-> incremental load; copy matching files onto the existing baseline
```

### Modified Time Normalization And File `LastModified`

Decision:

```text
Runtime normalizes supplied modifiedDatetimeStart values to UTC.
Runtime normalizes supplied modifiedDatetimeEnd values to UTC.
Connectors own normalizing file item LastModified values before exposing them as NavigationElement.LastModified.
Fast Clone relies on both sides being comparable UTC instants.
```

Existing runtime behavior:

```text
TransferRuntimePayloadHelper.GetDateTimeProperty parses string payload values with DateTimeStyles.AssumeUniversal and calls ToUniversalTime().
String payload values without an explicit timezone are therefore treated as UTC by existing behavior.
DateTime payload values are also converted with ToUniversalTime().
FileNavigationHelper compares runtime-normalized modified-time bounds directly with NavigationElement.LastModified.
FileNavigationHelper does not re-normalize NavigationElement.LastModified.
BinaryDataPreReadStage normalizes single-file profile LastModified values with ToUniversalTime() before comparison.
```

Existing connector behavior for the primary Fast Clone path:

```text
LakehouseNavigator sets NavigationElement.LastModified = item.LastModified?.ToUniversalTime().
AzureBlobFSNavigator sets NavigationElement.LastModified = item.LastModified?.ToUniversalTime().
AzureBlobFSUtils sets NavigationElement.LastModified = item.LastModified?.ToUniversalTime().
```

Contract:

```text
For Fast Clone-supported connectors, LastModified returned through navigation must represent the source object's last-modified instant as a UTC instant.
The generic file filter is allowed to compare NavigationElement.LastModified directly with runtime-normalized modified-time bounds.
A leaf file without LastModified is unsupported for modified-time filtering and must fail instead of being silently included or excluded.
Folders without LastModified may be skipped by the modified-time filter according to existing navigation behavior.
```

Rationale:

- The Fast Clone range contract is only meaningful when payload timestamps and file timestamps are comparable instants.
- Keeping file `LastModified` normalization in connectors preserves connector-specific SDK semantics at the boundary.
- Runtime can reuse existing native modified-time filtering without adding connector-specific time handling.
- Failing on missing leaf-file `LastModified` avoids silent data loss or over-copy in incremental mode.

### Temp Location Under `_delta_log`

Decision:

```text
Use _delta_log/.tmp/<runId>/ for temporary Delta log artifacts.
```

Trade-off:

- Option A: Use a sibling temp folder such as `_delta_log_tmp/`.
- Option B: Use temp names under canonical `_delta_log`.
- Option C: Write directly to canonical `_delta_log`.

Chosen: Option B.

Rationale:

- Keeps temp artifacts scoped to the table log area.
- Avoids exposing canonical commit files during main copy.
- Enables ADLS Gen2 namespace rename from temp to final.
- Keeps cleanup targeted and simple.
- Delta readers should ignore nested temp paths because they do not match top-level Delta log artifact names.

Rejected:

```text
Writing directly to canonical _delta_log paths
```

This is rejected because it can expose commits before all referenced data files are copied.

### Post-Copy Runs Only After Main Copy Success

Decision:

```text
PostCopyTask is a separate workflow sub-job and runs only after the previous non-cleanup stage succeeds.
```

Failure behavior:

```text
main copy succeeds    -> post-copy runs
main copy fails       -> post-copy does not run
main copy is canceled -> post-copy does not run
```

Cleanup jobs are separate and may run after success, failure, or cancellation if added to the workflow.

Rationale:

- Prevents publishing Delta logs after incomplete main copy.
- Uses existing workflow semantics.
- Avoids new orchestration primitives.

### Post-Copy Is Object-Storage Artifact Finalization

Decision:

```text
Post-copy finalizes object-store artifacts only.
It does not use Delta SDK.
```

Post-copy should not perform:

```text
Delta snapshot loading
Delta action parsing
Delta protocol validation
Delta checkpoint interpretation
Delta commit generation
```

Post-copy should perform:

```text
artifact name recognition
artifact ordering
object-store publication
```

Missing temp roots and empty classified artifact lists are successful no-ops. Post-copy does not infer success or failure from copied-file telemetry, per-worker counters, or marker files.

### Checkpoint And `_last_checkpoint` Handling

Decision:

```text
JSON commit files are correctness-critical.
Checkpoint files and _last_checkpoint are performance artifacts and are published best-effort.
_last_checkpoint is published as-is only when checkpoint publication has not failed in the current run.
```

The publisher does not parse checkpoint metadata or validate `_last_checkpoint` references. It only classifies artifact names, publishes JSON commits as required artifacts, publishes checkpoint parquet files best-effort, and then publishes `_last_checkpoint` best-effort if checkpoint publication in the current run did not fail.

No-op behavior:

```text
Missing _delta_log/.tmp/<activityId>/:
  non-fatal; post-copy succeeds as a no-op.

Existing temp root with no publishable Delta log artifact names:
  non-fatal; post-copy succeeds as a no-op.
```

Failure policy:

```text
JSON commit publish failure:
  fatal; fail post-copy and surface the error.

Checkpoint publish failure:
  non-fatal; log warning and continue.

_last_checkpoint publish/overwrite failure:
  non-fatal; log warning and continue.
```

Rationale:

- JSON commits are the authoritative Delta transaction log and are required for downstream readers to observe the copied table state.
- `_last_checkpoint` is an optimization pointer.
- Checkpoint parquet files are optimization artifacts that speed log replay but are not required when JSON log history is available.
- Missing or stale `_last_checkpoint` does not corrupt the table if JSON log history is available.
- The implementation does not synthesize, rewrite, or infer `_last_checkpoint.size`.
- Post-copy no-op must be based on durable staged artifacts, not telemetry, process-local counters, or marker files, because Fast Clone can run concurrently across threads and distributed workers.
- This concurrency is internal to one Fast Clone execution. It does not permit another workload to write to the same sink table or prefix while Fast Clone is running.

### Deterministic Publication Order Is Required

Decision:

```text
Post-copy must sort/classify artifacts in memory before publishing.
```

Rationale:

- Storage listing order is not a safe correctness dependency.
- Runtime recursive/parallel navigation may affect ordering.
- Delta publication order is semantic, not just lexicographical.
- Post-copy can fail midway; deterministic ordering ensures partial publication is predictable.
- Sorting metadata in memory is cheap compared with storage listing and object operations.

Safe publication order:

```text
1. JSON commit files by version ascending; required
2. checkpoint parquet files by version ascending, then checkpoint part number if multipart; best-effort
3. _last_checkpoint last if checkpoint publication did not fail; best-effort overwrite
```

Why:

- JSON commits define the authoritative Delta history.
- Checkpoints are optimization artifacts.
- `_last_checkpoint` points readers to checkpoint files, so it is published after checkpoint artifact attempts and skipped when any checkpoint publication fails in the current run.

### Object Store Rename Semantics

Decision:

```text
Use existing file-system/object-store rename abstraction.
```

ADLS Gen2:

```text
temp path -> final path uses namespace rename
```

This can be atomic within the same filesystem/path constraints.

S3:

```text
temp key -> final key is implemented as CopyObject + DeleteObject
```

S3 has no true atomic rename. A successful copy-to-final operation makes the final key visible as a complete object, but the copy and delete together are not one atomic transition.

S3 delete permission is required for the supported Fast Clone workflow. The execution identity must be able to delete run-scoped temp Delta log artifacts after copy-to-final and during cleanup.

S3 visibility contract for Fast Clone publication:

```text
CopyObjectAsync succeeds:
  The canonical destination object is complete and visible for read/list/head operations.

CopyObjectAsync fails, times out, or the process loses the response:
  The outcome is ambiguous from the runtime's point of view.
  The canonical destination object may or may not exist.
  If the canonical destination object exists, it is expected to be a complete object, not partial content.
  Retry logic must verify the canonical destination instead of assuming absence.

CopyObjectAsync succeeds and DeleteObjectAsync fails:
  The canonical destination object is visible.
  The temp source object may also remain under _delta_log/.tmp/<runId>/.
  Cleanup must tolerate the remaining temp object.
  The permission requirement still applies; tolerated leftovers are an operational recovery behavior, not an indication that delete permission is optional.
```

Current S3 connector behavior:

```text
The side-by-side AmazonS3 RenameAsync implementation checks source existence, checks target absence,
calls CopyObjectAsync from temp key to final key, then calls DeleteObjectAsync on the temp key.
It rejects an existing target key and does not currently honor the publisher's allow-overwrite conflict action.
```

Implications:

- JSON commit publication becomes visible at successful copy-to-final, not at temp deletion.
- The S3 CopyObject path does not expose partial canonical Delta log artifacts; the retry concern is ambiguous existence or content mismatch, not partial final JSON content.
- Existing canonical JSON commit files during retry may represent a prior ambiguous-success attempt and should be handled idempotently when they match the staged source artifact.
- `_last_checkpoint` overwrite through S3 rename is not guaranteed by the current connector behavior because the connector rejects existing targets.
- S3 delete permission is required for temp cleanup after successful copy-to-final and for cleanup jobs that remove leftover temp artifacts.
- S3 retry and cleanup behavior must tolerate both temp and final keys existing after partial publication.
- S3 does not provide the same namespace-rename atomicity as ADLS Gen2.

Trade-off:

- Option A: Design separate per-connector finalization APIs.
- Option B: Use existing runtime storage abstractions.

Chosen: Option B.

Rationale:

- Existing connectors already expose enough capability.
- No need to add connector-specific APIs for this feature.
- Keeps implementation smaller and lower-risk.

```mermaid
flowchart LR
    A[Temp artifact under _delta_log/.tmp/runId] --> B{Sink type}

    B -->|ADLS Gen2| C[Namespace rename]
    C --> D[Canonical _delta_log artifact]

    B -->|S3| E[CopyObject temp to final]
    E --> G[Canonical artifact visible]
    G --> F[Delete temp object]
    G --> D
    F --> H[Temp artifact removed]

    C -. atomic within filesystem constraints .-> D
    E -. final key complete and visible after successful copy .-> D
    G -. delete may fail; temp artifact may remain .-> A
```

### Existing Connector APIs Are Sufficient

Decision:

```text
Do not add new connector API for listing or finalization.
```

Existing APIs:

```csharp
IConnection.Navigate(...)
IContinuationTokenNavigator.Navigate(...)
IConnection.GetItemProfile(...)
IFileSystemOperation.RenameAsync(...)
IMultipartRead.OpenReadAsync(...)
```

Rationale:

- ADLS Gen2, Lakehouse source access, and S3 already support relevant listing/profile/finalization paths.
- New APIs increase connector implementation burden and test surface.
- Existing native modified-time filters are sufficient under the trusted `LastModified` contract.

### Source Versus Temp Enumeration

Final decision:

```text
During main-copy partition enumeration, enumerate the source table root through native file semantics.
During post-copy publication, enumerate the run-scoped sink temp prefix _delta_log/.tmp/<runId>/.
```

Rationale:

- Source root enumeration is needed before copy so data files and Delta log artifacts are copied through the normal binary path.
- Source listing uses existing native modified-time filtering.
- No connector-side filter should be removed for `_delta_log` during Fast Clone; the same LastModified contract applies to logs and data files.
- The sink temp prefix is scoped by activity/run id, so post-copy can use one sink-side listing and does not need source access.
- Post-copy still classifies and sorts in memory before publication, so correctness does not depend on storage listing order.

Implementation split:

```text
Native source enumeration: data files + _delta_log artifacts selected by LastModified/full-load mode
MultipartWriteSink: rewrite top-level _delta_log artifacts to _delta_log/.tmp/<activityId>/
DeltaLogPublisher: enumerate _delta_log/.tmp/<activityId>/ on the sink and publish canonical artifacts; no-op when missing or empty
```

## Post-Copy Artifact Classification

Recognized artifacts:

```text
00000000000000000010.json
00000000000000000010.checkpoint.parquet
00000000000000000010.checkpoint.0000000001.0000000003.parquet
_last_checkpoint
```

Ignore files that do not match known top-level Delta log artifact names.

Publication order keys:

```text
Commit JSON:
  kindOrder = 0
  version = parsed numeric version

Checkpoint parquet:
  kindOrder = 1
  version = parsed numeric version
  part = parsed part number or 0

_last_checkpoint:
  kindOrder = 2
```

`_last_checkpoint` is published as-is after checkpoint artifact attempts when no checkpoint publication failed in the current run. Publication remains best-effort.

## Implementation Approach

### Payload Conversion And Service Propagation

Fast Clone has one public intent flag, but it appears at different layers according to each layer's payload shape.

Key files:

```text
Source/Common/DataTransferCommon/HelperMethods/CopyExecutorPayloadHelper.cs
Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/CopyPayloadBuilder.cs
Source/Common/TridentPayloadTranslation/ConnectionConverters/LakeHouseConverter.cs
```

Required behavior:

```text
Trident / authoring input:
  activity.typeProperties.EnableDeltaFastClone = true

Payload conversion:
  CopyExecutorPayloadConverter.ExtractPayloadProperties(...)
  -> ExtractTransferRule(...)
  -> copies activity type properties except source and sink into rule properties

Transfer service:
  CopyPayloadBuilder.SetDeltaFastClonePropertiesIfNeeded(...)
  -> reads originalJobPayload.GetRuleProperties().EnableDeltaFastClone
  -> stamps sink write properties on original and transfer payloads
  -> does not validate Delta format or direct binary copy feasibility

Runtime:
  reads rule.EnableDeltaFastClone as the gate
  derives source read and sink write markers only after the gate is present
```

Lakehouse payload translation must also preserve the Fast Clone connector contract. When `activity.typeProperties.EnableDeltaFastClone` is true, Lakehouse conversion must not switch the resolved linked service to the `LakehouseTable` connector because the Fast Clone runtime path expects Lakehouse connector settings with Delta source/sink formats.

### Runtime Validation And Legacy Delta Bypass

Runtime validates Fast Clone before sink writes begin.

Key files:

```text
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Runtime/Pipeline/Rules/PreProcessStage.cs
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Runtime/Pipeline/Rules/ProcessSinkStage.cs
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Runtime/Pipeline/Rules/ProcessPreCopyMainJobOnlyStage.cs
Source/Common/TransferRuntime/Src/Tasks/CopyTask.cs
Source/Plugins/Formats/DeltaDataFileSerialization/Src/DeltaSerializer.cs
```

Required behavior:

```text
PreProcessStage stamps source read intent early so source partition enumeration uses Fast Clone listing.
ProcessSinkStage validates Delta source/sink and direct binary copy support.
ProcessSinkStage relies on the client-supplied modified-time window for Fast Clone enumeration.
ProcessSinkStage validates format and direct-binary-copy feasibility, not source Delta semantic correctness.
ProcessSinkStage stamps validated source read and sink write properties and skips legacy Delta logger initialization.
ProcessPreCopyMainJobOnlyStage skips pre-copy table action for Fast Clone.
CopyTask skips Delta table schema preprocessing for Fast Clone.
DeltaSerializer skips legacy pre-copy/logger work and uses Fast Clone post-copy/cleanup paths.
```

### Native Source Enumeration

Fast Clone source enumeration should be file-native.

Required behavior:

```text
If EnableDeltaFastClone is false:
  keep existing Delta enumeration behavior.

If EnableDeltaFastClone is true:
  recursively enumerate the source table root using existing modified-time filtering over modifiedDatetimeStart and modifiedDatetimeEnd.
```

Do not do this for Fast Clone:

```text
Load Delta snapshot.
Call snapshot.GetFiles() for the copy set.
Compute snapshotVersion for log selection.
Map modifiedDatetimeStart or modifiedDatetimeEnd to Delta JSON versions.
Remove connector-side modified-time filters for _delta_log.
Select checkpoints by Delta reconstruction windows.
```

The native listing should preserve source-relative paths so the sink can write data files to their final paths and rewrite top-level `_delta_log` artifacts to temp paths.

Known runtime/temp folders under `_delta_log`, such as `_delta_log/.tmp/`, should not be treated as canonical Delta log artifacts for publication.

### Main Copy Path Rewrite

The destination path for binary streams is controlled by `TransferStream.Name`.

Current binary copy flow:

```text
FileItemInfo.Path
-> TransferStream.RawNavigatedName
-> TransferStream.Name
-> MultipartWriteSink.CreateWriteAsync(BaseDirectory, stream.Name)
```

Important files:

```text
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Runtime/Common/DeltaLogTempPathHelper.cs
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Multipart/MultipartFileReadProcessor.cs
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Runtime/Pipeline/Stages/SinkStage.cs
Source/Common/TransferRuntime/Src/DataTransferClientLibrary/Multipart/MultipartWriteSink.cs
```

Key behavior:

- Native source enumeration produces both data files and `_delta_log` files selected by the load mode.
- `MultipartFileReadProcessor.GetStream(...)` preserves the source path in `stream.RawNavigatedName`.
- `BinarySinkStageProcessor.PopulateStreamName(...)` determines the sink-relative `stream.Name`.
- `MultipartWriteSink.CreateMultiPartWritable(...)` writes to `multipartSink.BaseDirectory + stream.Name`.
- `DeltaLogTempPathHelper.TryGetTempPathForDeltaLogArtifact(...)` recognizes top-level Delta log artifacts and derives the temp-relative sink path.

Implementation point:

```text
MultipartWriteSink.ConsumeStreams(...)
```

Feature-gated logic before `streamName = stream.Name`:

```text
if EnableDeltaFastClone is true and stream.RawNavigatedName is a top-level _delta_log artifact:
    write artifact to _delta_log/.tmp/<activityId>/<artifact file name>
```

Do not rewrite data file paths.

### Post-Copy Publisher

The storage-level publisher is implemented by:

```text
DeltaLogPublisher
```

Responsibilities:

```text
list _delta_log/.tmp/<runId>/
filter known Delta log artifact names
return successfully when the temp root is missing or no publishable artifacts are found
classify artifacts
sort by publication order
publish JSON commits as required artifacts
publish checkpoint artifacts best-effort
publish _last_checkpoint last as best-effort overwrite when checkpoint publication did not fail
```

Avoid:

```text
Delta SDK
Delta transaction JSON parsing
Delta snapshot load
Delta commit generation
```

The publisher does not parse Delta transaction JSON or `_last_checkpoint` JSON content.

### Post-Copy Wiring

Use existing post-copy task wiring.

Relevant components:

```text
CopyPayloadBuilder.ExractPostCopyStage(...)
TransferServiceExternalCommandHelper.NeedStageForPostCopy(...)
PluginPropertiesHelper.SupportPostCopy(...)
PostCopyTask
BulkPostCopyTask
DeltaSerializer.ExecutePostOperation(...)
DeltaSerializer.PublishDeltaLogFromTempFolder(...)
DeltaLogPublisher.Publish(...)
```

`PostCopyTask` invokes:

```text
sink format IOperation.ExecutePostOperation(...)
sink connector IOperation.ExecutePostOperation(...)
```

For this feature, prefer format-level post-copy because the behavior is Delta-specific.

```mermaid
sequenceDiagram
    participant Service as Transfer Service
    participant Builder as CopyPayloadBuilder
    participant Workflow as TransferWorkflowExecutor
    participant Copy as CopyTask
    participant Post as PostCopyTask
    participant Format as Delta Format Operation
    participant Store as Object Store

    Service->>Builder: Build workflow payload
    Builder-->>Service: Main copy + post-copy sub-jobs
    Workflow->>Copy: Start main copy
    Copy->>Store: Write data files to final paths
    Copy->>Store: Write log artifacts to _delta_log/.tmp/runId
    Copy-->>Workflow: Completed
    Workflow->>Post: Start post-copy
    Post->>Format: ExecutePostOperation(...)
    Format->>Store: List temp artifacts
    Format->>Store: Rename/copy-finalize to canonical _delta_log
    Post-->>Workflow: Completed
```

### Cleanup

Cleanup may run after success, failure, or cancellation if added to the workflow.

Cleanup should target:

```text
_delta_log/.tmp/<runId>/
```

Cleanup must tolerate:

```text
missing files
partially copied files
already renamed files
```

## Impact To Existing Components

### TransferRuntime Binary Copy

Impact:

- Add or adjust Fast Clone native source enumeration.
- Add path rewrite for Delta log artifacts.
- Feature-gated by `EnableDeltaFastClone`.
- Preserve existing behavior for all non-feature scenarios.

Key files:

```text
DeltaFormatHelper.cs or the source partition enumeration helper used by Delta source reads
MultipartWriteSink.cs
DeltaLogTempPathHelper.cs
```

### Transfer Payload / Properties

Use one feature intent property:

```text
EnableDeltaFastClone
```

Layer-specific ownership:

```text
Client / Trident authoring:
  activity.typeProperties.EnableDeltaFastClone is the public opt-in.

Payload conversion / service / runtime:
  rule.EnableDeltaFastClone is the canonical service/runtime gate.

Runtime and service-derived markers:
  source.read.EnableDeltaFastClone and sink.write.EnableDeltaFastClone are internal intent markers.
  These markers alone do not enable Fast Clone when rule.EnableDeltaFastClone is missing or false.
```

Property ownership:

```text
Transfer Service:
    Reads EnableDeltaFastClone from rule properties.
    Propagates EnableDeltaFastClone to sink write properties when the user opts in.
    Does not treat a top-level payload property as the canonical gate.

Runtime:
    Reads EnableDeltaFastClone from rule properties.
    Validates Delta source/sink and direct binary copy support.
    Treats missing modifiedDatetimeStart as initial load.
    Treats present modifiedDatetimeStart as incremental load.
    Stamps source read and sink write properties as needed after validation.
    Uses existing ActivityId as the temp run id.

Connector constants:
    ConnectorProperty.DeltaLoggerFolderPath = _delta_log
    ConnectorProperty.DeltaLogTempFolderPath = .tmp
```

Do not introduce separate internal flags such as `EnableDeltaLogTempWrite`, `DeltaLogTempRunId`, or `DeltaLogTempRoot`. The single user/runtime intent flag keeps service/runtime ownership clear.

### Post-Copy Format Operation

Impact:

- Add or extend Delta format post-copy operation.
- Use existing storage abstractions for list/rename.
- No Delta SDK dependency required.
- Missing or empty staged Delta log temp artifacts should complete as no-op.
- `_last_checkpoint` publication should remain best-effort and should be skipped when checkpoint publication failed in the current run.

### Connectors

No new connector API required.

Existing connector capabilities used:

```text
Navigate
GetItemProfile
RenameAsync
DeleteFolder/DeleteFile for cleanup
```

Connector requirement for Fast Clone:

```text
NavigationElement.LastModified for files must represent the source object's UTC last-modified instant before runtime modified-time filtering evaluates it.
```

### Tests

Required tests:

- Trident payload translation keeps Lakehouse Fast Clone on the `Lakehouse` connector path even when `useLakeHouseTableConnector` is true.
- Payload conversion moves authoring `activity.typeProperties.EnableDeltaFastClone` into runtime `rule.EnableDeltaFastClone`.
- Transfer Service reads Fast Clone from rule properties and stamps sink write properties only when the service/runtime gate is enabled.
- A top-level-only `EnableDeltaFastClone` payload is not treated as the canonical service/runtime gate.
- A sink-write-marker-only payload does not enable the runtime gate.
- Fast Clone initial and incremental loads pass both `modifiedDatetimeStart` and `modifiedDatetimeEnd` as UTC-normalized instants.
- Fast Clone source enumeration applies both lower and upper modified-time bounds.
- Runtime still fails fast when source/sink formats are not Delta.
- Runtime still fails fast when direct binary copy is not available.
- Runtime does not validate source Delta table semantic correctness; source validity is a contract precondition.
- Fast Clone is covered for ADLS Gen2 and S3 sinks.
- S3 sink coverage includes delete permission for temp artifact cleanup.
- Sink exclusivity is documented and test plans avoid concurrent external writers to the same sink table.
- Initial load native listing copies full physical table, including data files and `_delta_log` artifacts.
- Incremental native listing copies data files and `_delta_log` artifacts according to trusted `LastModified`.
- Runtime-normalized `modifiedDatetimeStart` and `modifiedDatetimeEnd` are compared against UTC-normalized connector file `LastModified`.
- Fast Clone-supported connectors expose navigated file `LastModified` as a UTC instant.
- Leaf files without `LastModified` fail modified-time filtering instead of being silently copied or skipped.
- Fast Clone source enumeration does not use Delta SDK `snapshot.GetFiles()` as the copy-set source.
- Main copy writes data files to final paths and Delta log artifacts to `_delta_log/.tmp/<runId>/`.
- Post-copy publishes JSON commits in ascending version order.
- Post-copy treats JSON commit publication failure as fatal.
- Post-copy treats a missing `_delta_log/.tmp/<activityId>/` path as a successful no-op.
- Post-copy treats an existing temp path with no publishable Delta log artifacts as a successful no-op.
- Post-copy no-op behavior does not depend on copied-file telemetry, process-local counters, distributed counters, or marker files.
- Post-copy attempts checkpoint publication before `_last_checkpoint` but tolerates checkpoint publication failure.
- Post-copy publishes `_last_checkpoint` as best-effort only when checkpoint publication did not fail in the current run.
- Post-copy tolerates `_last_checkpoint` overwrite failure and leaves the previous hint in place.
- Post-copy JSON commit failure after some JSON commits leaves a predictable committed prefix and fails the run for retry.
- Checkpoint or `_last_checkpoint` failure does not fail the run from a functional correctness perspective.
- S3 finalization uses copy-to-final and delete-temp via existing rename abstraction.
- S3 finalization treats successful CopyObjectAsync as final-key visibility and treats failed/unknown CopyObjectAsync as ambiguous until the canonical key is checked.
- S3 retry tolerates a canonical JSON commit that already exists from an earlier ambiguous-success attempt when it matches the staged source artifact.
- S3 cleanup tolerates temp artifacts left behind after successful copy-to-final and failed delete-temp.
- ADLS Gen2 finalization uses namespace rename.
- Cleanup tolerates partially copied or already-published temp artifacts.
- Existing binary copy tests continue to pass.
- Cross-machine copy still sets post-copy-aware behavior where applicable.

Functional coverage should include:

```text
ADLS Gen2 two-phase Fast Clone:
  Lakehouse source table
  ADLS Gen2 Delta sink
  phase 1: initial load with modifiedDatetimeStart and modifiedDatetimeEnd against a sink with no clone baseline
  phase 2: incremental load with modifiedDatetimeStart and modifiedDatetimeEnd against the same sink baseline
  verify direct binary copy telemetry, canonical _delta_log publication, and _delta_log/.tmp/<activityId> cleanup after each phase
  read the sink Delta table after each phase and verify correctness against the expected source table content

S3 two-phase Fast Clone:
  Lakehouse source table
  S3 Delta sink
  phase 1: initial load with modifiedDatetimeStart and modifiedDatetimeEnd against a sink prefix with no clone baseline
  phase 2: incremental load with modifiedDatetimeStart and modifiedDatetimeEnd against the same sink prefix
  run with S3 delete permission for _delta_log/.tmp/<activityId> cleanup
  verify direct binary copy telemetry, canonical _delta_log publication, and _delta_log/.tmp/<activityId> cleanup after each phase
  read the sink Delta table after each phase and verify correctness against the expected source table content
  do not use AmazonS3DeltaOnboardingConnectorHelper; define the S3 sink payload directly with generic S3 functional-test conventions
```

Table-read correctness should compare deterministic row content, row count, and schema-sensitive values. The comparison must not depend on storage listing order, physical file order, or reader order; use stable sorting or multiset comparison.

## Operational Semantics

Main copy failure:

```text
PostCopyTask does not run.
Cleanup may run if configured.
Canonical _delta_log remains unpublished for this run.
```

JSON commit publication failure:

```text
Some canonical JSON commit artifacts may be published.
Because JSON commits are published in ascending version order, partial publication is predictable.
The post-copy stage fails so the run can be retried.
```

S3 JSON commit publication retry:

```text
If CopyObjectAsync succeeds, the canonical JSON commit file is complete and visible.
If the runtime does not receive a successful CopyObjectAsync response, the canonical file may still exist.
If the canonical file exists after an ambiguous CopyObjectAsync outcome, it should be treated as a complete object and validated by content comparison rather than as partial content.
Before retry treats an existing canonical JSON commit as a conflict, it should verify whether the canonical artifact matches the staged source artifact.
If it matches, the retry can treat that artifact as already published and continue with the next commit.
If it differs, fail post-copy because Delta commit files are immutable and conflicting content indicates corruption or an unsafe concurrent writer.
```

S3 temp delete failure after successful copy-to-final:

```text
The canonical artifact is already visible.
The temp artifact may remain under _delta_log/.tmp/<activityId>/.
Cleanup must tolerate and remove leftover temp artifacts when possible.
S3 delete permission is still required by the supported contract; this failure mode describes recovery when a delete attempt fails after publication.
```

Concurrent sink writes during Fast Clone:

```text
Unsupported.
The sink table or prefix must be exclusive to the Fast Clone operation during main copy and post-copy.
If another workload writes canonical Delta log artifacts in the same sink table, publication ordering and table state are outside the supported contract.
Runtime may fail when it sees conflicting canonical commit content, but that detection does not make concurrent writes safe.
```

Invalid source Delta table:

```text
Unsupported.
Runtime assumes the source Delta table is valid and frozen before the clone starts.
Runtime validates source format metadata and direct-binary-copy feasibility, not source Delta transaction correctness.
An invalid source table may be copied as-is or fail later when read, depending on the invalid state.
```

Checkpoint publication failure:

```text
Non-fatal.
Log warning and continue.
Checkpoint files are performance artifacts; readers can replay JSON commit logs.
```

`_last_checkpoint` publication failure:

```text
Non-fatal.
Leave the previous canonical _last_checkpoint in place when overwrite fails.
The table remains functionally readable through JSON commit logs.
Performance may be lower until a later run refreshes checkpoint metadata.
```

Missing or empty staged Delta log artifacts:

```text
Non-fatal.
Post-copy succeeds as a no-op.
This covers incremental runs where main binary copy succeeds but no Delta log artifacts are selected by the LastModified range.
The decision is based on durable staged artifacts only, not marker files or copied-file telemetry.
```

## Final Design Summary

The final design is:

```text
1. User intent is represented by a single EnableDeltaFastClone flag.
2. Trident/authoring payloads carry the public opt-in as activity.typeProperties.EnableDeltaFastClone.
3. Payload conversion maps activity type properties, except source and sink, into runtime rule properties.
4. Transfer Service and runtime use rule.EnableDeltaFastClone as the canonical gate.
5. Source read and sink write EnableDeltaFastClone properties are derived internal markers, not client gates.
6. Lakehouse Fast Clone stays on the Lakehouse connector path and Delta source/sink format path; it does not switch to LakehouseTable connector.
7. Transfer Service propagates intent only; runtime owns feasibility validation.
8. Runtime requires Delta source, Delta sink, and direct binary copy support.
9. Copy job orchestration passes modifiedDatetimeStart and modifiedDatetimeEnd for every Fast Clone iteration.
10. Initial load targets a sink with no existing clone baseline, and runtime copies the full physical table selected by the trusted time window.
11. Incremental load targets a sink with an existing baseline, and runtime copies files in the trusted time window onto that baseline.
12. Payload modified-time values are normalized to UTC by runtime before filtering.
13. Connector file LastModified values must represent UTC instants before reaching NavigationElement.LastModified.
14. LastModified is trusted for range selection across data files and _delta_log artifacts.
15. Fast Clone uses native file listing for the copy set.
16. Fast Clone does not use Delta SDK snapshot.GetFiles() to select data files.
17. Runtime assumes the source Delta table is valid and frozen; it does not validate source Delta semantic correctness.
18. Supported sink types are ADLS Gen2 and S3.
19. The sink table or prefix must be exclusive to the Fast Clone operation; concurrent external writers are unsupported.
20. Main copy performs direct binary copy for all selected data files and Delta log artifacts.
21. Data files are written to final sink paths.
22. Top-level source Delta log artifacts are written to _delta_log/.tmp/<activityId>/.
23. PostCopyTask runs only after main copy succeeds.
24. DeltaSerializer invokes DeltaLogPublisher during post-copy.
25. Post-copy does not use Delta SDK or parse Delta transaction actions.
26. Post-copy classifies and sorts temp artifacts in memory.
27. JSON commits are published by version ascending.
28. Checkpoints are published after JSON commits as best-effort performance artifacts.
29. _last_checkpoint is best-effort overwritten last when checkpoint publication did not fail in the current run.
30. Missing or failed _last_checkpoint publication is tolerated; JSON logs remain authoritative.
31. JSON commit publication failure is fatal and fails post-copy for retry.
32. For S3, successful CopyObjectAsync makes the canonical artifact complete and visible, but CopyObjectAsync failure or unknown outcome is ambiguous until the canonical key is checked.
33. S3 finalization is non-atomic copy-to-final/delete-temp; S3 delete permission is required, and cleanup/retry must tolerate both temp and final keys existing after partial publication.
34. Functional tests simulate initial load and incremental load against the same sink baseline and verify correctness by reading the resulting Delta table.
35. S3 functional tests use direct S3 payloads and do not depend on AmazonS3DeltaOnboardingConnectorHelper.
36. Cleanup deletes _delta_log/.tmp/<activityId>/ and tolerates missing/already-published artifacts.
37. Existing connector list/profile/read/rename/delete APIs are reused.
38. Missing or empty staged Delta log artifacts are successful post-copy no-ops.
39. Post-copy no-op does not depend on copied-file telemetry, local sink counters, distributed counters, or marker files.
40. No new connector API is introduced for listing order or finalization.
```