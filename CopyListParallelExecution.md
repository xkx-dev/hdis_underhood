# Copy List Parallel Execution Design

## Overview

This document describes the design and workflow for executing copy list items in parallel with optimized concurrency. The feature enables concurrent execution to maximize machine utilization while maintaining a good balance between performance and cost.

## Motivation

Previously, when a copy job contained a copy list (multiple source-sink pairs), the copies were dispatched sequentially or as separate subjobs to remote machines. This design introduces local parallel execution to:

1. **Maintain Performance**: Ensure copy performance remains consistent with increased concurrency
2. **Maximize Utilization**: Better utilize machine resources through parallel execution
3. **Reduce Cost**: Lower infrastructure costs by running more copies on fewer machines
4. **Control Resources**: Limit concurrent execution to prevent resource exhaustion

## Key Concepts

### Copy List
A copy list is a collection of source-sink pairs in a single transfer payload. Each item in the list represents one copy operation with its own source, sink, and copy configuration.

### Copy Status
Each copy list item has a `SourcePreCheckStatus`:
- **Skip**: Should not be executed (e.g., empty copy flagged by `isEmptyCopy`)
- **Failed**: Pre-check or validation failed
- **Started**: Marked for execution (unique jobId assigned)
- **PendingStart**: Exceeds `maxLocalExecutionCount`, will be dispatched remotely

### Execution Modes
- **Parallel Mode** (`copyListParallelCount > 0`): All Started copies execute locally via `InitializeCopyListDispatcher()` in `CopyTaskBase.Execute()`. No "main copy" runs on the primary thread — all copies are launched as background tasks.
- **Legacy Mode** (`copyListParallelCount` not set or 0): Original subjob dispatch logic via `SourcePreCheckAndDispatchCopyList()` in `DoCopy()`. First pending copy runs on the master node, rest dispatched as remote subjobs.

## Architecture Components

### 1. CopyListPrecheckDispatchRunner
**Location**: `Source/Common/TransferRuntime/Src/Tasks/Common/CopyListPrecheckDispatchRunner.cs`

**Responsibilities**:
- Read `copyListParallelCount` and `maxLocalExecutionCount` from rule properties
- Determine execution mode (local parallel vs remote subjobs)
- Run precheck: mark items as Started/Skip/PendingStart based on `isEmptyCopy` and `maxLocalExecutionCount`
- Assign unique jobId to each Started item
- Create subjobs on the service side
- Generate merged payloads for remaining copies via `BuildPayloadFromCopyListItem()`

**Key Methods**:
- `PreCheckAndDispatch()`: Run precheck and dispatch copy list
- `RunPrecheck()`: Mark items with status and assign jobIds
- `DispatchCopyList()`: Dual-mode dispatch (parallel vs legacy)
- `GetRemainingCopyPayloads()`: Build complete payloads for all Started copies using `BuildPayloadFromCopyListItem()`
- `ShouldExecuteWithThreadMode()`: Returns true if `copyListParallelCount > 0`
- `GetParallelCount()`: Get configured parallel count

### 2. CopyTask
**Location**: `Source/Common/TransferRuntime/Src/Tasks/CopyTask.cs`

**Responsibilities**:
- Override `InitializeCopyListDispatcher()` to detect copy list payloads and initialize the dispatcher
- Launch all Started copies as background tasks via `StartRemainingCopiesInBackground()`
- Control concurrency using `SemaphoreSlim`
- Execute individual copies via `ExecuteSingleCopy()` (creates child `CopyTask` instances)
- Override `WaitForRemainingOperationsToComplete()` to wait for all background tasks

**Key Methods**:
- `InitializeCopyListDispatcher()`: Override — creates dispatcher, runs precheck+dispatch, starts background copies. Returns `true` for parallel mode.
- `StartRemainingCopiesInBackground()`: Launch `Task.Run` for each remaining copy with semaphore-based concurrency control
- `ExecuteSingleCopy()`: Serialize payload, create child `CopyTask`, call `Execute()`
- `WaitForRemainingOperationsToComplete()`: Override — `Task.WaitAll()` on background tasks, log errors
- `SourcePreCheckAndDispatchCopyList()`: Legacy path only (called from `PrepareCopyPipeline()` in `DoCopy()`)

### 3. CopyTaskBase
**Location**: `Source/Common/TransferRuntime/Src/Tasks/CopyTaskBase.cs`

**Responsibilities**:
- Provide execution framework for all copy tasks
- Route to parallel or legacy path via `InitializeCopyListDispatcher()`
- Call `WaitForRemainingOperationsToComplete()` after parallel execution
- Skip `InitializeServiceClient()` if `serviceClient` is already set (child tasks reuse parent's client)

**Key Methods**:
- `Execute()`: Main entry point. Calls `InitializeCopyListDispatcher()` first:
  - If returns `true` (parallel mode): calls `WaitForRemainingOperationsToComplete()`, skips `DoCopy()`
  - If returns `false` (legacy/single copy): runs normal `InitializeServiceClient()` → `DoCopy()` → `NotifyResultAndCleanup()`
- `WaitForRemainingOperationsToComplete()`: Virtual method, default does nothing
- `InitializeCopyListDispatcher()`: Virtual method, default returns `false`
- `InitializeServiceClient()`: Skips if `serviceClient` is already non-null (for child tasks)

### 4. PropertiesHelper
**Location**: `Source/Common/DataContract/DataTransferDataContract/HelperMethods/PropertiesHelper.cs`

**Responsibilities**:
- `BuildPayloadFromCopyListItem()`: Build a complete payload from a copy list item by merging source/sink/rule from the original payload. Neither input is mutated (both are deep-cloned).

### 5. CopyServiceImpl
**Location**: `Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/CopyServiceImpl.cs`

**Responsibilities**:
- Create subjobs for copy list items
- Honor `jobId` from rule properties when present (set by runtime for parallel execution)
- Fall back to `GenerateJobId()` for legacy behavior

**Key Methods**:
- `GenerateCopyListPayload()`: For each copy item, checks if `jobId` exists in rule properties. If so, uses it; otherwise generates one.

### 6. ServiceClient
**Location**: `Source/Common/ServiceClients/TransferServiceClient/ServiceClient.cs`

**Change**: `CompleteJobV2()` changed from non-virtual to `virtual` to support mocking in tests.

### 7. MockServiceClient (CopyTaskRunner)
**Location**: `Source/Common/TransferRuntime/CopyTaskRunner/CopyTaskHelper.cs`

**Responsibilities**:
- Mock `CreateSubJob` (override, virtual in base)
- Mock `CompleteJob` / `CompleteJobV2` (using `new` keyword since base methods are not all virtual)
- Default behavior: return empty responses without hitting real service

### 8. MockServiceClient (V2TestHelper)
**Location**: `Source/Common/TransferRuntime/Tests/FunctionalTests/TransferRuntimeTest/V2TestHelper.cs`

**Responsibilities**:
- Mock `CreateSubJob` (override) and `CompleteJobV2` (override, now virtual in base)
- Used by `TestCopyTaskList()` for functional tests

## Workflow

### Phase 1: Entry Point — CopyTaskBase.Execute()

```
┌─────────────────────────────────────────────────────────────┐
│ CopyTaskBase.Execute()                                      │
│                                                             │
│ 1. Call InitializeCopyListDispatcher()                      │
│    └─> CopyTask override checks:                           │
│        • IsSupportCopyList EC flag                          │
│        • payload.IsCopyListPayload()                       │
│        • copyListParallelCount > 0                         │
│                                                             │
│ 2a. Returns TRUE (parallel mode):                          │
│     → WaitForRemainingOperationsToComplete()               │
│     → Return TaskResult                                    │
│                                                             │
│ 2b. Returns FALSE (legacy/single copy):                    │
│     → InitializeServiceClient()                            │
│     → DoCopy() (includes SourcePreCheckAndDispatch for     │
│       legacy copy list, or normal single copy)             │
│     → NotifyResultAndCleanup()                             │
│     → Return TaskResult                                    │
└─────────────────────────────────────────────────────────────┘
```

### Phase 2: InitializeCopyListDispatcher (Parallel Mode)

```
┌─────────────────────────────────────────────────────────────┐
│ CopyTask.InitializeCopyListDispatcher()                     │
│                                                             │
│ 1. Clone originalTransferPayload                           │
│                                                             │
│ 2. Create CopyListPrecheckDispatchRunner                   │
│    • Reads copyListParallelCount from rule                 │
│    • Reads maxLocalExecutionCount from rule (default: 24)  │
│                                                             │
│ 3. Call PreCheckAndDispatch()                              │
│    ├─> RunPrecheck(): Mark items with status               │
│    │   • isEmptyCopy=true → Skip                           │
│    │   • startedCount < maxLocalExecutionCount → Started   │
│    │     + assign unique jobId                             │
│    │   • else → PendingStart (remote dispatch)             │
│    └─> DispatchCopyList(): Create subjobs on service       │
│                                                             │
│ 4. Check ShouldExecuteWithThreadMode()                     │
│    → true: Call StartRemainingCopiesInBackground()         │
│    → return true                                           │
└─────────────────────────────────────────────────────────────┘
```

### Phase 3: Start Background Copies

```
┌─────────────────────────────────────────────────────────────┐
│ StartRemainingCopiesInBackground()                          │
│                                                             │
│ 1. Get remaining payloads                                  │
│    • GetRemainingCopyPayloads() returns ALL Started copies  │
│    • Each payload built via BuildPayloadFromCopyListItem() │
│    • copyListParallelCount removed from rule               │
│    • copyList removed from payload                         │
│                                                             │
│ 2. Initialize SemaphoreSlim(parallelCount, parallelCount)  │
│    • All slots available immediately                       │
│    • Controls max concurrent copies                        │
│                                                             │
│ 3. For each remaining payload:                             │
│    Task.Run(async () => {                                  │
│      await semaphore.WaitAsync(cancellationToken)          │
│      try { ExecuteSingleCopy(payload, copyId) }            │
│      catch { collect exception }                           │
│      finally { semaphore.Release() }                       │
│    })                                                      │
└─────────────────────────────────────────────────────────────┘
```

### Phase 4: ExecuteSingleCopy

```
┌─────────────────────────────────────────────────────────────┐
│ ExecuteSingleCopy(payload, copyId)                          │
│                                                             │
│ 1. Serialize payload to JSON                               │
│                                                             │
│ 2. Create new TaskInfo                                     │
│    • TaskId = Guid.NewGuid()                               │
│    • JobId = parent JobId                                  │
│    • InputData = serialized payload                        │
│                                                             │
│ 3. Create child CopyTask(taskInfo)                         │
│    • Set serviceClient = parent's ServiceClient            │
│    • Set Credential = parent's Credential                  │
│    • Set Plugins = parent's Plugins                        │
│                                                             │
│ 4. Call copyTask.Execute()                                 │
│    • InitializeCopyListDispatcher() returns false           │
│      (child payload has no copyList)                       │
│    • Normal single-copy path:                              │
│      InitializeServiceClient() → skipped (already set)     │
│      DoCopy() → execute copy pipeline                      │
│      NotifyResultAndCleanup() → CompleteJobV2 to service   │
└─────────────────────────────────────────────────────────────┘
```

### Phase 5: Execution Flow Timeline

```
Timeline View (parallelCount = 2, 4 Started copies):
─────────────────────────────────────────────────────────────►

InitializeCopyListDispatcher():
  │ Clone payload
  │ RunPrecheck (mark Started, assign jobIds)
  │ DispatchCopyList (CreateSubJob on service)
  └─> StartRemainingCopiesInBackground()
       │  SemaphoreSlim(2, 2) — 2 slots available
       │
       ├─> Task.Run(Copy 1) → WaitAsync → Execute immediately
       ├─> Task.Run(Copy 2) → WaitAsync → Execute immediately
       ├─> Task.Run(Copy 3) → WaitAsync → blocked (0 slots)
       └─> Task.Run(Copy 4) → WaitAsync → blocked (0 slots)

Background execution:
  Copy 1:  [═══════════════════]
  Copy 2:  [═══════════════════════════]
                               │ Copy 1 done, Release()
                               ▼
  Copy 3:                       [═══════════════════════════]
                                         │ Copy 2 done, Release()
                                         ▼
  Copy 4:                                 [════════════════════]

WaitForRemainingOperationsToComplete():
  │ Task.WaitAll(all 4 tasks)
  │ Log exceptions if any
  └─> Return TaskResult
```

### Phase 6: JobId Flow

```
┌─────────────────────────────────────────────────────────────┐
│ Runtime: RunPrecheck()                                      │
│                                                             │
│ For each Started copy:                                     │
│   newJobId = Guid.NewGuid()                                │
│   ruleProperties[jobId] = newJobId                         │
│                                                             │
│ Result: Each copy has unique jobId BEFORE CreateSubJob     │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ Service: GenerateCopyListPayload()                          │
│                                                             │
│ For each copy item:                                        │
│   existingJobId = ruleProperties.GetProperty<Guid?>(jobId) │
│                                                             │
│   if (existingJobId.HasValue):                             │
│     payload[jobId] = existingJobId.Value  // honor runtime │
│   else:                                                    │
│     payload[jobId] = GenerateJobId(...)   // legacy        │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ Runtime: GetRemainingCopyPayloads()                         │
│                                                             │
│ For each Started copy:                                     │
│   mergedPayload = item.BuildPayloadFromCopyListItem(       │
│       originalTransferPayload)                             │
│                                                             │
│ Result: Each payload has unique jobId + full properties    │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ Runtime: ExecuteSingleCopy()                                │
│                                                             │
│ Child CopyTask reads payload → extracts jobId              │
│ CompleteJobV2 uses this jobId to notify service            │
└─────────────────────────────────────────────────────────────┘
```

### Phase 7: Error Handling

```
┌─────────────────────────────────────────────────────────────┐
│ Error Handling Strategy                                     │
│                                                             │
│ Each Background Copy:                                      │
│   • Runs in try-catch inside Task.Run                      │
│   • Exceptions collected in copyListExecutionExceptions    │
│   • Logged with copyId for correlation                     │
│   • Semaphore released in finally block                    │
│   • Does NOT fail other copies or the overall task         │
│                                                             │
│ WaitForRemainingOperationsToComplete():                    │
│   • Task.WaitAll catches AggregateException                │
│   • Logs each inner exception                              │
│   • Logs summary (N failures or all succeeded)             │
│   • Does NOT re-throw → TaskResult always Completed        │
│                                                             │
│ Rationale:                                                 │
│   • Each copy completes independently on the service       │
│   • Partial success better than total failure              │
│   • CopyTask.Execute() → CompleteJobV2 reports per-copy   │
│     status to service, so failures are tracked             │
└─────────────────────────────────────────────────────────────┘
```

## Configuration

### Parameter: copyListParallelCount

**Location**: Rule properties in transfer payload

**Type**: Integer

**Values**:
- **Not set or 0**: Disable parallel execution (legacy subjob dispatch behavior)
- **1**: Sequential local execution (one copy at a time, single semaphore slot)
- **N (> 1)**: Parallel execution with N concurrent copies

### Parameter: maxLocalExecutionCount

**Location**: Rule properties in transfer payload

**Type**: Integer

**Default**: 24

**Purpose**: Limits how many copy list items are marked as Started for local execution. Items beyond this limit are marked as PendingStart and dispatched remotely via the service.

### Parameter: isEmptyCopy

**Location**: Rule properties of individual copy list items

**Type**: Boolean

**Purpose**: If true, the item is marked as Skip and not executed locally.

**Example**:
```json
{
  "rule": {
    "copyListParallelCount": 3,
    "maxLocalExecutionCount": 24,
    "SupportCopyList": true
  },
  "copyList": [
    {
      "source": { "readProperties": { "table": "table1" } },
      "sink": { "writeProperties": { "table": "sink1" } },
      "rule": { "copyId": "guid1" }
    },
    {
      "source": { "readProperties": { "table": "table2" } },
      "sink": { "writeProperties": { "table": "sink2" } },
      "rule": { "copyId": "guid2" }
    }
  ]
}
```

## Status Handling

### Copy Item Status Flow (Parallel Mode)

```
Condition                          Status Assigned      Execution
─────────────────────────────     ──────────────────   ──────────
isEmptyCopy = true            →   Skip             →   NOT executed
startedCount < maxLocalExec   →   Started + jobId  →   Execute locally
startedCount >= maxLocalExec  →   PendingStart     →   Remote dispatch
```

### SubJob Creation

All items (Started, Skip, PendingStart) are included in the subjob:
- **Started**: Execute locally, tracked in subjob with pre-assigned jobId
- **Skip**: Included in subjob, NOT executed locally
- **PendingStart**: Included in subjob, dispatched remotely by service

## Logging and Telemetry

### Key Log Points

1. **Parallel Count**
   - Log: "CopyList parallel count is set to: {N}"

2. **Status Marking**
   - Log: "Marked {N} items as Started, {M} items kept as Skip/Failed"

3. **Remaining Payloads**
   - Log: "Prepared {N} remaining copy payloads for local execution"

4. **Background Launch**
   - Log: "Starting {N} remaining copies with parallel count: {P}"
   - Log: "Max concurrent background copies: {P}, initial available slots: {P}"

5. **Copy Start/Completion**
   - Log: "Starting execution of copy with copyId: {copyId}"
   - Log: "Completed execution of copy with copyId: {copyId}, Result: {state}"

6. **Copy Failure**
   - Log: "Failed to execute copy with copyId: {copyId}, Error: {message}"
   - Includes full stack trace

7. **Final Summary**
   - Log: "{N} remaining copies failed during execution"
   - Or: "All {N} remaining copies completed successfully"

### Telemetry Context

Each log includes:
- **JobId**: Unique per copy (assigned in RunPrecheck)
- **ActivityId**: Shared across all copies in the list
- **CopyId**: Unique identifier for the copy list item

## Testing

### Test Infrastructure

#### MockServiceClient (CopyTaskRunner)
- `CreateSubJobHandler`: Func delegate for `CreateSubJob`
- `CompleteJobHandler`: Func delegate for `CompleteJob` (uses `new` keyword)
- `CompleteJobV2Handler`: Func delegate for `CompleteJobV2` (uses `new` keyword)
- Default: returns empty responses

#### MockServiceClient (V2TestHelper)
- `CreateSubJobHandler`: Func delegate for `CreateSubJob` (override)
- `CompleteJobV2Handler`: Func delegate for `CompleteJobV2` (override, base is virtual)
- Used by `TestCopyTaskList()` functional test method

#### TestCopyTaskList (V2TestHelper)
- Full copy task test method for copy list scenarios
- Uses `task.Execute()` instead of `task.DoCopy()` to exercise `InitializeCopyListDispatcher()` flow
- Sets up `MockServiceClient` with `CreateSubJobHandler` and `CompleteJobV2Handler`

#### TestCopyList (TridentLakeTestBase)
- Wraps `V2TestHelper.TestCopyTaskList()` with Lakehouse-specific setup
- `Cleanup()` accepts `originalSinkConnectionProperties` to handle copy list items that lack connection properties
- Preprocesses payloads with Lakehouse-specific rule parameters

### Test Scenarios

1. **Parallel Execution (parallelCount=1)**
   - Verify copies run sequentially (semaphore with 1 slot)

2. **Parallel Execution (parallelCount>1)**
   - Verify multiple copies run concurrently

3. **Status Handling**
   - Items with `isEmptyCopy=true` are marked Skip and not executed
   - Items beyond `maxLocalExecutionCount` are PendingStart

4. **JobId Uniqueness**
   - Each Started copy has unique jobId
   - Service honors jobId from payload

5. **Error Handling**
   - Individual copy failures are logged but don't fail the overall task

### Test File

**Location**: `Source/Common/TransferRuntime/Tests/FunctionalTests/TransferRuntimeTest/CopyRuntimeNativeCDCTest.cs`

**Test**: `TestAzureSQLDatabaseToLakehouseTable_NativeCDC_CopyList_ParallelExecution`

## Backward Compatibility

The implementation maintains full backward compatibility:

1. **Legacy Behavior (copyListParallelCount not set or 0)**
   - `InitializeCopyListDispatcher()` returns false
   - `DoCopy()` → `PrepareCopyPipeline()` → `SourcePreCheckAndDispatchCopyList()` runs legacy dispatch
   - First pending copy runs on master node, rest dispatched as remote subjobs
   - No change in behavior

2. **Existing Code Paths**
   - All existing copy list logic in `SourcePreCheckAndDispatchCopyList()` remains unchanged
   - Non-copy-list copies are unaffected
   - Service-side `GenerateCopyListPayload()` handles both modes (jobId from payload or generated)

3. **Configuration**
   - Feature is opt-in via `copyListParallelCount` parameter
   - Default behavior unchanged

## Performance Considerations

### Benefits
- **Reduced Latency**: No remote dispatch overhead
- **Better Resource Utilization**: Execute on local machine
- **Lower Cost**: Fewer machines/tasks needed
- **Faster Completion**: Parallel execution of copies

### Trade-offs
- **Resource Contention**: All copies compete for local resources
- **Memory Usage**: Multiple CopyTask instances in memory
- **Thread Pool**: Uses thread pool for parallel execution
- **Error Isolation**: One machine failure affects all copies

### Recommendations
- Set `copyListParallelCount` based on machine resources
- Use `maxLocalExecutionCount` to limit items executed locally (default: 24)
- Monitor memory and CPU usage
- Use parallelCount=1 for resource-constrained environments
- Consider remote dispatch for very large copy lists

## References

- **PR**: #1998278
- **Branch**: xiaoyz/copylist-parallel-execution
- **Related Files**:
  - `Source/Common/TransferRuntime/Src/Tasks/Common/CopyListPrecheckDispatchRunner.cs`
  - `Source/Common/TransferRuntime/Src/Tasks/CopyTask.cs`
  - `Source/Common/TransferRuntime/Src/Tasks/CopyTaskBase.cs`
  - `Source/Common/DataContract/DataTransferDataContract/HelperMethods/PropertiesHelper.cs`
  - `Source/Common/DataContract/DataTransferDataContract/Constants/TransferProperty.cs`
  - `Source/Common/ServiceClients/TransferServiceClient/ServiceClient.cs`
  - `Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/CopyServiceImpl.cs`
  - `Source/Common/TransferRuntime/CopyTaskRunner/CopyTaskHelper.cs`
  - `Source/Common/TransferRuntime/Tests/FunctionalTests/TransferRuntimeTest/V2TestHelper.cs`
  - `Source/Common/TransferRuntime/Tests/FunctionalTests/TransferRuntimeTest/TridentLake/TridentLakeTestBase.cs`
  - `Source/Common/TransferRuntime/Tests/FunctionalTests/TransferRuntimeTest/CopyRuntimeNativeCDCTest.cs`
