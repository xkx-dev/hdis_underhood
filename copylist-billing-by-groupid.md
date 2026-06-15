# Change Plan: CopyList Billing Aggregation by GroupId

## Problem Statement

Currently, billing for **CopyList-type copy activities** is calculated **per individual CopyId**. Each CopyId has its own `TransferStartTime` and `TransferEndTime`, and billing duration is computed independently for each. The per-CopyId billing reference is returned inside each sub-job's status response.

For CopyList jobs that share a `GroupId`, we want to:
1. **Remove per-CopyId billing** from individual sub-job status responses
2. **Log GroupId** for each sub-job so operators can correlate CopyIds with groups (not in response)
3. **Calculate billing duration per group** (min start, max end across all CopyIds in the group)
4. **Log GroupBillingDetails** for debugging/auditing (not in response), containing a JSON map of GroupId → duration details

## Current Behavior

```
GetTransferJobStatus response:
├── (parent level) Results:
│   ├── BilledComputeCost: "00:16:00"
│   ├── BillingReference: "{...overall billing...}"
│   └── EffectiveIntegrationRuntimeList: [...]
│
├── JobStatusList[0] (CopyId A, GroupId=G1):
│   └── Results:
│       ├── BilledComputeCost: "00:05:00"
│       └── BillingReference: "{...per-CopyId A billing...}"  ← individual billing
│
├── JobStatusList[1] (CopyId B, GroupId=G1):
│   └── Results:
│       ├── BilledComputeCost: "00:03:00"
│       └── BillingReference: "{...per-CopyId B billing...}"  ← individual billing
│
├── JobStatusList[2] (CopyId C, GroupId=G2):
│   └── Results:
│       └── BillingReference: "{...per-CopyId C billing...}"
│
└── JobStatusList[3] (CopyId D, GroupId=G2):
    └── Results:
        └── BillingReference: "{...per-CopyId D billing...}"
```

Each CopyId's billing is extracted in `ExtractDetailBillingReferencePerCopyId()` → `BillingManager.CalculateComputeBilling(jobWorkflow)` using individual start/end times.

## Desired Behavior

```
GetTransferJobStatus response:
├── (parent level) Results:
│   ├── BilledComputeCost: "00:10:00"          ← only at parent level
│   ├── BillingReference: "{...overall billing (uses TotalBillableDuration)...}"
│   └── EffectiveIntegrationRuntimeList: [...]
│   (GroupBillingDetails is LOGGED only, not in response)
│
├── JobStatusList[0] (CopyId A):
│   └── Results:
│       └── (NO billing fields at all)  ← no BilledComputeCost, no BillingReference
│                                       ← GroupId NOT in response (logged instead)
│
├── JobStatusList[1] (CopyId B):
│   └── Results:
│       └── (NO billing fields)
│
├── JobStatusList[2] (CopyId C):
│   └── Results:
│       └── (NO billing fields)
│
└── JobStatusList[3] (CopyId D):
    └── Results:
        └── (NO billing fields)
```

**Logging:**
- GroupId mapping is **logged** (not in response) with pattern: `CopyId A: {JobId1: G1, JobId2: G1}`
- GroupBillingDetails is **logged** at parent level for debugging/auditing

**Response changes:**
- Per-CopyId billing is **completely removed** from sub-job responses (no `BilledComputeCost`, no `BillingReference`)
- `BilledComputeCost` is only at parent level
- GroupId is **NOT** in sub-job Results (logged only)
- GroupBillingDetails is **logged only** (not in response) for debugging/auditing
- CopyIds with **no GroupId** (null) continue to have no per-CopyId billing; they are not included in GroupBillingDetails log
- Existing `BillingReference` and `TotalBillableDuration` at the parent level are changed to use per-group aggregated times
- Billing calculation and logging only happen when `NeedBilling` returns true (avoids unnecessary work for InProgress jobs)

## Key Components

### Existing Code References

| Component | File | Purpose |
|-----------|------|---------|
| `DataTransferJobEntity.GroupId` | [DataTransferJobEntity.cs](../Source/Common/TransferServiceDataAccessLib/DataTransferJobEntity.cs#L180) | GroupId property on job entity (already exists) |
| `DataTransferJobEntity.CopyId` | [DataTransferJobEntity.cs](../Source/Common/TransferServiceDataAccessLib/DataTransferJobEntity.cs#L175) | CopyId property on job entity |
| `DataTransferJobEntity.EnableCopyList` | [DataTransferJobEntity.cs](../Source/Common/TransferServiceDataAccessLib/DataTransferJobEntity.cs#L177) | CopyList flag |
| `ExtractDetailBillingReferencePerCopyId()` | [TransferServiceImpl.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/TransferServiceImpl.cs#L2773) | Per-CopyId billing extraction (to be removed from sub-job path) |
| `CreateTransferJobStatusResponsePerCopyId()` | [TransferServiceImpl.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/TransferServiceImpl.cs#L2634) | Builds per-CopyId status response |
| `GetTransferJobStatus()` | [TransferServiceImpl.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/TransferServiceImpl.cs#L2449) | Main entry — builds parent response + iterates sub-jobs |
| `CreateTransferJobStatusResponse()` | [TransferServiceImpl.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/TransferServiceImpl.cs#L2491) | Builds parent-level response with BillingReference |
| `BillingManager.CalculateComputeBilling()` | [BillingManager.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/Billing/BillingManager.cs) | Calculates billing from a JobWorkflow |
| `BillingManager.GetJobDuration()` | [BillingManager.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/Billing/BillingManager.cs) | Duration = endTime - startTime |
| `TransferJobHelper.GetWorkflowDictionaryByCopyId()` | [TransferJobHelper.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/JobV2/Util/TransferJobHelper.cs) | Maps CopyId → JobWorkflow |
| `AddTotalBillableDurationForFabric()` | [TransferServiceImpl.cs](../Source/Services/TransferService/Src/TransferServiceWebRole/BusinessLogic/TransferServiceImpl.cs#L2915) | Fabric-specific billing aggregation |

### Current Billing Flow

```
GetTransferJobStatus()
  ├→ CreateTransferJobStatusResponse()   ← parent-level: BilledComputeCost, BillingReference
  └→ foreach subJob:
       └→ CreateTransferJobStatusResponsePerCopyId()  ← sub-job level: per-CopyId BillingReference
            └→ ExtractDetailBillingReferencePerCopyId(jobWorkflow)
                 └→ BillingManager.CalculateComputeBilling(jobWorkflow)
                      └→ GetJobDuration(startTime, endTime)  ← per individual CopyId
```

### New Billing Flow

```
GetTransferJobStatus()
  ├→ CreateBaseJobStatusResponse()     ← parent-level: core fields (NO billing)
  │
  ├→ if (isCopyList):                  ← Simple check: response.Status.SubJobStatusList != null
  │    ├→ foreach subJob:
  │    │    └→ CreateBaseJobStatusResponse()           ← sub-job: core fields only (NO billing at all)
  │    │
  │    └→ if (NeedBilling):            ← Only when billing is needed
  │         ├→ BuildCopyIdAndGroupIdMappings()  ← single-pass: builds copyId→leaves and groupId→leaves
  │         ├→ LogAllGroupIdMappings(copyIdDict) ← log CopyId: {jobId: groupId}
  │         └→ AddBillingPerGroup(groupIdDict)   ← parent: BilledComputeCost + BillingReference
  │              └→ CalculateGroupBilling()
  │                   └→ GetAggregatedGroupTimes() → GetJobDuration(minStart, maxEnd)
  │    └→ else:
  │         └→ jobStatusResponse.Results[BilledComputeCost] = TimeSpan.Zero  ← parent only
  │
  └→ else (single job):
       └→ AddBillingPerJob()           ← BilledComputeCost + BillingReference
            └→ ExtractDetailBillingReference()
```

## Proposed Changes

### Refactoring Architecture

The existing code has significant duplication between `CreateTransferJobStatusResponse` and `CreateTransferJobStatusResponsePerCopyId`. The refactoring decouples billing from base response creation and removes the EC-gated code path.

#### New Method Structure

| Method | Responsibility | BilledComputeCost | BillingReference | GroupBillingDetails (Logged) | GroupId (Logged) |
|--------|----------------|-------------------|------------------|------------------------------|------------------|
| `CreateBaseJobStatusResponse` | Core response fields (status, timing, data, IR info) | ❌ | ❌ | ❌ | ❌ |
| `AddBillingPerJob` | Single job billing | ✅ | ✅ | ❌ | ❌ |
| `BuildCopyIdAndGroupIdMappings` | Walk workflow tree → two dicts (copyId→leaves, groupId→leaves) | ❌ | ❌ | ❌ | ❌ |
| `LogAllGroupIdMappings` | Log CopyId: {jobId: groupId} for all copies | ❌ | ❌ | ❌ | ✅ (logged) |
| `AddBillingPerGroup` | Parent billing for CopyList + logging | ✅ | ✅ | ✅ (logged, not in response) | ❌ |

#### Key Design Decisions

1. **Billing decoupled from base response**: `CreateBaseJobStatusResponse` handles only core fields. Billing is added by separate methods based on job type.

2. **No EC check**: Instead of `EnableCopyListGroupBilling` exposure control, use simple check: `bool isCopyList = response.Status.SubJobStatusList != null`

3. **Remove `CreateTransferJobStatusResponsePerCopyId`**: Replaced by `CreateBaseJobStatusResponse` (no billing methods needed for sub-jobs)

4. **Remove `AddAdditionalStatusForCopyListSubJob`**: No billing fields at sub-job level at all

5. **Replace `GetWorkflowDictionaryByCopyId`**: New `BuildCopyIdAndGroupIdMappings` walks the workflow tree once and outputs two lightweight dictionaries (copyId→leaves and groupId→leaves). Only called when `NeedBilling` is true.

6. **Remove `GetGroupedWorkflows`**: No longer needed — `BuildCopyIdAndGroupIdMappings` builds the groupId dict directly

7. **Lazy billing**: `BuildCopyIdAndGroupIdMappings`, logging, and billing calculation only run when `NeedBilling(response.Status)` is true. For InProgress jobs, no workflow dictionary is built.

8. **Remove EC JSON file**: Delete the `EnableCopyListGroupBilling` configuration

#### Refactored `GetTransferJobStatus`

```csharp
public static GetTransferJobStatusResponse GetTransferJobStatus(...)
{
    var response = GetJobStatus(...);
    var jobStatusResponse = CreateBaseJobStatusResponse(response, ...);  // No billing
    
    bool isCopyList = response.Status.SubJobStatusList != null;
    
    if (isCopyList)
    {
        // Build sub-job responses — NO billing at sub-job level
        foreach (var subJob in response.Status.SubJobStatusList)
        {
            var subResponse = CreateBaseJobStatusResponse(...);
            subResponse.CopyId = subJob.CopyId;
            jobStatusResponse.JobStatusList.Add(subResponse);
        }
        
        // Only do billing + logging when needed
        if (NeedBilling(response.Status))
        {
            BuildCopyIdAndGroupIdMappings(dataManager, userId, request.JobId,
                out var copyIdToLeaves, out var groupIdToLeaves);
            
            LogAllGroupIdMappings(copyIdToLeaves, request.JobId, activityId);
            AddBillingPerGroup(jobStatusResponse, response, request, userId, activityId, groupIdToLeaves);
        }
        else
        {
            jobStatusResponse.Results[Constants.BilledComputeCost] = TimeSpan.Zero.ToString();
        }
    }
    else
    {
        // Single job billing
        AddBillingPerJob(jobStatusResponse, response, ...);  // BilledComputeCost + BillingReference
    }
    
    return jobStatusResponse;
}
```

#### Methods to Delete

- `CreateTransferJobStatusResponse()` — replaced by `CreateBaseJobStatusResponse` + billing methods
- `CreateTransferJobStatusResponsePerCopyId()` — replaced by `CreateBaseJobStatusResponse` (no billing for sub-jobs)
- `AddAdditionalStatusForCopyListSubJob()` — no billing at sub-job level
- `GetWorkflowDictionaryByCopyId()` — replaced by `BuildCopyIdAndGroupIdMappings`
- `GetGroupedWorkflows()` — replaced by `BuildCopyIdAndGroupIdMappings`
- `EnableCopyListGroupBilling` EC configuration and JSON file

### 1. Add GroupId-Aware Time Aggregation in BillingManager (already implemented)

**File:** `BillingManager.cs`

```csharp
public static (DateTime? StartTime, DateTime? EndTime) GetAggregatedGroupTimes(
    IEnumerable<JobWorkflow> groupWorkflows)
```

Returns min start time and max end time across all workflows in the group.

### 2. Add Group-Level Billing Calculation (already implemented)

**File:** `BillingManager.cs`

```csharp
public static IEnumerable<BillingInfo> CalculateComputeBillingForGroup(
    IEnumerable<JobWorkflow> groupWorkflows, Guid userId, Guid activityId)
```

### 3. Implement `CreateBaseJobStatusResponse` (NO billing)

**File:** `TransferServiceImpl.cs`

New method that builds the core response without any billing fields:

```csharp
private static GetTransferJobStatusResponse CreateBaseJobStatusResponse(
    GetJobStatusResponse response, Guid userId, Guid jobId, Guid activityId, bool workflowV2)
{
    // Adjust computer cost for canceled non-V2 jobs
    var computerCost = response.Status.JobMetadata.ComputeCost;
    // ... (existing cost adjustment logic)
    
    // Build base response
    var jobStatus = new GetTransferJobStatusResponse()
    {
        JobStatus = ...,
        Errors = ...,
        OperationStatus = ...,
        TransferStartTime = ...,
        TransferEndTime = ...,
        Results = ...,
        DataSizeInbound = ...,
        DataSizeOutbound = ...,
        ComputerCost = computerCost
    };
    
    // Add staging transfer results if applicable
    // Add EffectiveIntegrationRuntime (if V2)
    // Add EffectiveIntegrationRuntimeList (if V2)
    // Add SubJobsStatusCode (if applicable)
    
    // NO BilledComputeCost, NO BillingReference — handled by billing methods
    return jobStatus;
}
```

### 4. Implement `AddBillingPerJob` (single job billing)

**File:** `TransferServiceImpl.cs`

Handles billing for non-CopyList jobs:

```csharp
private static void AddBillingPerJob(
    GetTransferJobStatusResponse jobStatus, 
    GetJobStatusResponse response, 
    Guid userId, Guid jobId, Guid activityId)
{
    if (NeedBilling(response.Status) && jobStatus.ComputerCost != null)
    {
        jobStatus.Results[Constants.BilledComputeCost] = jobStatus.ComputerCost.Value.ToString();
        
        // Add BillingReference via ExtractDetailBillingReference
        var isLookup = Utilities.IsV2QueryJob(response.Status.JobMetadata);
        var isVnet = BillingManager.IsVNetIR(response.Status.JobMetadata.IntegrationRuntimeType);
        // ... (existing billing reference logic)
    }
    else
    {
        jobStatus.Results[Constants.BilledComputeCost] = TimeSpan.Zero.ToString();
    }
}
```

### 5. Implement `BuildCopyIdAndGroupIdMappings` (replaces `GetWorkflowDictionaryByCopyId` + `GetGroupedWorkflows`)

**File:** `TransferServiceImpl.cs` (or `TransferJobHelper.cs`)

Walks the workflow tree **once** and outputs two lightweight dictionaries. Only called when `NeedBilling` is true:

```csharp
internal static void BuildCopyIdAndGroupIdMappings(
    ITransferServiceDataManager dataManager,
    Guid userId,
    Guid jobId,
    out Dictionary<Guid, List<JobWorkflow>> copyIdToLeafWorkflows,
    out Dictionary<Guid, List<JobWorkflow>> groupIdToLeafWorkflows)
{
    // Walk workflow tree once, collecting leaf workflows
    // For each leaf: add to copyIdToLeafWorkflows[copyId]
    // For each leaf with GroupId: add to groupIdToLeafWorkflows[groupId]
}
```

### 6. Implement `LogAllGroupIdMappings` (replaces per-sub-job logging)

**File:** `TransferServiceImpl.cs`

Iterates the copyId dict and logs `CopyId {copyId}: {jobId: groupId, ...}` for each entry:

```csharp
private static void LogAllGroupIdMappings(
    Dictionary<Guid, List<JobWorkflow>> copyIdToLeafWorkflows,
    Guid mainJobId, Guid activityId)
{
    foreach (var kvp in copyIdToLeafWorkflows)
    {
        Guid copyId = kvp.Key;
        string message = BuildGroupIdMappingMessage(copyId, kvp.Value);
        if (!string.IsNullOrEmpty(message))
        {
            CustomLogInfo.CreateLogInfo(TraceCategory.Info, TraceMessageId.TransferServiceGetJobInfo)
                .AddJobId(mainJobId)
                .AddActivityId(activityId)
                .AddMessage(message)
                .Write();
        }
    }
}
```

### 7. Implement `AddBillingPerGroup` (parent-level group billing + logging)

**File:** `TransferServiceImpl.cs`

Now takes `Dictionary<Guid, List<JobWorkflow>>` (groupId → leaves) directly instead of the full workflow dict:

```csharp
public static void AddBillingPerGroup(
    GetTransferJobStatusResponse jobStatus,
    GetJobStatusResponse response,
    GetJobStatusRequest request,
    Guid userId, Guid activityId,
    Dictionary<Guid, List<JobWorkflow>> groupIdToLeafWorkflows)
{
    // Add BilledComputeCost at parent level
    if (NeedBilling(response.Status) && jobStatus.ComputerCost != null)
    {
        jobStatus.Results[Constants.BilledComputeCost] = jobStatus.ComputerCost.Value.ToString();
    }
    else
    {
        jobStatus.Results[Constants.BilledComputeCost] = TimeSpan.Zero.ToString();
    }
    
    // Calculate group billing directly from pre-grouped data
    CalculateGroupBilling(groupIdToLeafWorkflows, userId, request.JobId, activityId, ...);
    
    // Log GroupBillingDetails for debugging/auditing (NOT added to response)
    // Add BillingReference to response
}
```

## GroupBillingDetails JSON Schema (Logged Only)

GroupBillingDetails is **logged** for debugging/auditing, NOT added to the response:

```json
{
  "G1-guid-here": {
    "BillableDuration": [
      { "MeterType": "AzureIR", "Duration": 0.0833, "Unit": "DIU" }
    ],
    "TotalBillableDuration": [
      { "MeterType": "AzureIR", "Duration": 0.0833, "Unit": "DIU" }
    ]
  },
  "G2-guid-here": {
    "BillableDuration": [
      { "MeterType": "AzureIR", "Duration": 0.0833, "Unit": "DIU" }
    ],
    "TotalBillableDuration": [
      { "MeterType": "AzureIR", "Duration": 0.0833, "Unit": "DIU" }
    ]
  }
}
```

Each GroupId maps to its own aggregated billing duration breakdown by IR type. CopyIds with null GroupId are not included here.

## Per-CopyId Sub-Job Response (New Shape)

```json
{
  "JobStatus": "Completed",
  "TransferStartTime": "2026-04-09T10:00:00Z",
  "TransferEndTime": "2026-04-09T10:05:00Z",
  "Results": {
    "EffectiveIntegrationRuntime": "...",
    "EffectiveIntegrationRuntimeList": "[...]"
  },
  "CopyId": "A-guid-here"
}
```

- No `BilledComputeCost` in sub-job responses (only at parent level)
- No `BillingReference` in sub-job responses (handled at parent level)
- No `GroupId` in sub-job responses (logged only)

## Logging Output

**Sub-job GroupId mapping (logged by `LogAllGroupIdMappings`, only when billing is needed):**
```
CopyId 83733059-abb1-44ca-83ef-c7823970568f: {"jobId1": "G1-guid", "jobId2": "G1-guid"}
CopyId 146cde9a-3d3e-49e6-b30e-253935812309: {"jobId3": "G1-guid"}
CopyId c2523abd-b899-41dd-afe3-ef6a117230aa: {"jobId4": "G2-guid"}
```

**Group billing details (logged by `AddBillingPerGroup`):**
```
GroupBillingDetails for job <runId>: {"G1-guid": {"BillableDuration": [...], ...}, "G2-guid": {...}}
```

## Affected Scenarios

| Scenario | Impact |
|----------|--------|
| CopyList with GroupId set | **Changed** — no per-CopyId billing in sub-jobs; GroupId **logged** (not in response); GroupBillingDetails **logged only** (not in response) |
| CopyList without GroupId | **Changed** — no per-CopyId billing in sub-jobs; no GroupId logged; no entry in GroupBillingDetails log |
| Non-CopyList jobs | **No change** — uses `CreateBaseJobStatusResponse` + `AddBillingPerJob` |
| Lookup activities | **No change** |
| Fabric billing (TotalBillableDuration) | **Changed** — parent-level TotalBillableDuration uses group-aggregated times |
| VNet IR TTL mode | Handled in group billing calculation |

## Rollout Plan

1. **Phase 1 — Implementation**
   - Implement refactoring: `CreateBaseJobStatusResponse`, `AddBillingPerJob`, `BuildCopyIdAndGroupIdMappings`, `LogAllGroupIdMappings`, `AddBillingPerGroup`
   - Remove `CreateTransferJobStatusResponse`, `CreateTransferJobStatusResponsePerCopyId`, `AddAdditionalStatusForCopyListSubJob`
   - Remove `GetWorkflowDictionaryByCopyId`, `GetGroupedWorkflows`
   - Remove `EnableCopyListGroupBilling` EC check and JSON config
   - Add logging for GroupId mappings and GroupBillingDetails (only when billing needed)
   - Remove `BilledComputeCost` from sub-job responses

2. **Phase 2 — Testing**
   - Unit tests: group aggregation logic, GroupBillingDetails JSON structure, no billing in sub-jobs
   - Verify GroupId mappings appear in logs with correct format
   - Integration tests: end-to-end CopyList job with multiple GroupIds
   - Verify GroupBillingDetails appears in logs (not in response)
   - Test backward compatibility for non-CopyList jobs

3. **Phase 3 — Deployment**
   - Deploy to staging environment
   - Validate GroupBillingDetails log output matches expectations
   - Deploy to production

## Edge Cases

| Case | Handling |
|------|----------|
| Group with single CopyId | GroupBillingDetails still contains that group; duration equals individual billing |
| All CopyIds in group have null start/end times | Group entry in GroupBillingDetails has zero/empty duration |
| Mixed IR types within a group | Aggregate per IR type separately within GroupBillingDetails entry |
| GroupId is null | No GroupId in sub-job Results; no entry in GroupBillingDetails |
| Some CopyIds in group finished, others still running | Only compute at final completion (existing behavior preserved) |

## Risk Assessment

| Risk | Mitigation |
|------|------------|
| Breaking change — consumers expect per-CopyId billing in sub-jobs | `BilledComputeCost` and `BillingReference` at parent level provides overall billing. Sub-job `BilledComputeCost` was never used by consumers. |
| GroupBillingDetails only in logs | Designed for debugging/auditing; not a breaking change as it's never been in response |
| GroupId not populated for legacy jobs | Null GroupId = no GroupId logged, no entry in GroupBillingDetails log |
| Performance improvement | `BuildCopyIdAndGroupIdMappings` only called when `NeedBilling` is true; single-pass instead of clone + re-group |
| `GetWorkflowDictionaryByCopyId` removal | Replaced by `BuildCopyIdAndGroupIdMappings` which avoids cloning full JobWorkflow objects |
