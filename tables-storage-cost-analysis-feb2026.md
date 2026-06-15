# Storage Data Stored — Cost Analysis (Feb 2026)

**Service Tree:** `be843032-68ed-46bf-bb85-803b58fd1235`
**Period:** February 1–28, 2026
**Cluster:** `azurespendro.westus.kusto.windows.net` / `CostAggregation`

---

## Executive Summary

| Metric | Value |
|---|---|
| **Total Storage Data Stored Cost** | **~$285,054** |
| **Tables Data Stored** | ~8.8 TB / ~$238,854 |
| **Tiered Block Blob Hot ZRS Data Stored** | ~15.9 TB / ~$46,200 |
| **Top patterns (hdjobstore + tasktable + gsm + hdmds)** | 93% of total cost |

---

## Cost by Category

| Category | Storage (TB) | Monthly Cost | % of Total |
|---|---:|---:|---:|
| **hdjobstore\*** (Copy Service) | ~5.35 TB | $147,093 | 61.6% |
| **tasktable\*** (Task Management) | ~2.37 TB | $65,554 | 27.4% |
| **datatransfermds** | ~0.16 TB | $3,641 | 1.5% |
| **Other (agent, auth, bifrost, etc.)** | ~0.06 TB | ~$2,600 | 1.1% |
| **Remaining subs (outside top 10)** | ~0.86 TB | ~$20,000 | 8.4% |

---

## Top 10 Subscriptions

| # | Subscription Name | Subscription ID | Storage (GB) | Cost (USD) | % of Total |
|---|---|---|---:|---:|---:|
| 1 | ADMS_PROD_WestEurope | `7f3462d8-c994-4d24-b96c-6559a13cdfb2` | 2,515,021 | $69,308 | 29.0% |
| 2 | ADMS_PROD_EastUS | `03ee6c10-b70e-4d18-aeda-34f2aeaeec96` | 1,509,421 | $41,716 | 17.5% |
| 3 | ADMS_PROD_EastUS2 | `7afb3467-1c65-4528-a959-6cb5f5cdd7a6` | 1,349,670 | $37,201 | 15.6% |
| 4 | ADMS_PROD_NorthEurope | `f5f84bba-3933-4b91-9e70-d2d69b6b9a13` | 596,330 | $16,641 | 7.0% |
| 5 | ADMS_PROD_CentralUS | `3b020342-7745-4f21-a2d4-ec0454d97413` | 435,506 | $12,008 | 5.0% |
| 6 | ADMS_PROD_AustraliaEast | `e0dc3461-20d3-4e70-ad7a-e23964824afe` | 344,953 | $10,687 | 4.5% |
| 7 | ADMS_PROD_WestUS | `f0d12e4b-8ddb-4a56-bb40-de8de352c3e8` | 480,070 | $10,621 | 4.4% |
| 8 | ADMS_PROD_UKSouth | `1c142298-07ef-48e1-92bf-cd55340dbb82` | 303,490 | $8,684 | 3.6% |
| 9 | ADMS_PROD_SouthCentralUS | `269d7888-3df9-4423-aba1-ef89ae675e78` | 244,100 | $6,727 | 2.8% |
| 10 | ADMS_PROD_CanadaCentral | `0c46241d-7379-4222-b62d-8d7822ab698b` | 173,842 | $5,375 | 2.3% |

> Top 10 subs = **$218,968 (85%)** of total Tables storage cost.

---

## hdjobstore\* — Copy Service Job Stores

| Storage Account | Region | Subscription | Redundancy | Storage (GB) | Cost (USD) |
|---|---|---|---|---:|---:|
| hdjobstoreweu | westeurope | ADMS_PROD_WestEurope | ZRS | 1,543,586 | $42,507 |
| hdjobstoreeus | eastus | ADMS_PROD_EastUS | ZRS | 1,041,638 | $28,685 |
| hdjobstoreeus2 | eastus2 | ADMS_PROD_EastUS2 | ZRS | 931,632 | $25,655 |
| hdjobstorene | northeurope | ADMS_PROD_NorthEurope | ZRS | 467,349 | $12,870 |
| hdjobstorecus | centralus | ADMS_PROD_CentralUS | ZRS | 343,482 | $9,459 |
| hdjobstoreaue | australiaeast | ADMS_PROD_AustraliaEast | ZRS | 232,281 | $7,034 |
| hdjobstoreuks | uksouth | ADMS_PROD_UKSouth | ZRS | 212,001 | $6,004 |
| hdjobstorewus | westus | ADMS_PROD_WestUS | LRS | 256,161 | $5,648 |
| hdjobstorescu | southcentralus | ADMS_PROD_SouthCentralUS | ZRS | 197,796 | $5,447 |
| hdjobstorecac | canadacentral | ADMS_PROD_CanadaCentral | ZRS | 123,555 | $3,784 |
| **TOTAL** | | | | **~5.35 TB** | **$147,093** |

---

## tasktable\* — Task Management Tables

Each region has 3 table shards (tasktable1, tasktable2, tasktable3).

| Region | Storage (GB) | Cost (USD) |
|---|---:|---:|
| westeurope | 954,022 | $26,272 |
| eastus | 460,036 | $12,669 |
| eastus2 | 410,666 | $11,309 |
| northeurope | 119,543 | $3,292 |
| australiaeast | 103,248 | $3,127 |
| uksouth | 89,157 | $2,525 |
| centralus | 91,919 | $2,480 |
| canadacentral | 48,739 | $1,492 |
| southcentralus | 43,528 | $1,200 |
| westus | 53,863 | $1,188 |
| **TOTAL** | **~2.37 TB** | **$65,554** |

---

## Other Notable Storage Accounts

| Storage Account | Region | Type | Storage (GB) | Cost (USD) |
|---|---|---|---:|---:|
| datatransfermds | westus | LRS | 165,133 | $3,641 |
| Various agent accounts | multiple | ZRS/RA-GZRS | ~25,000 | ~$1,500 |
| Various auth accounts | multiple | RA-GZRS/RA-GRS | ~15,000 | ~$800 |
| Various bifrost accounts | multiple | ZRS | ~4,000 | ~$300 |

---

## Pricing Reference

| Redundancy | Approx. Rate ($/GB/Month) |
|---|---:|
| ZRS | ~$0.0275 |
| LRS | ~$0.022 |
| RA-GZRS | ~$0.062 |
| RA-GRS | ~$0.037 |

---

## Kusto Queries Used

### List all meter categories for a subscription
```kql
cluster('azurespendro.westus.kusto.windows.net').database('CostAggregation').SpendCombinedData_Monthly
| where SubscriptionId == '03ee6c10-b70e-4d18-aeda-34f2aeaeec96'
| where Timestamp between (datetime(2026-02-01) .. datetime(2026-02-28 23:59:59))
| summarize TotalCostUsd = round(sum(CostInUsd), 2) by MeterGuid
| join kind=inner MeterMapping_Materialized_Snapshot on $left.MeterGuid == $right.MeterGuid
| summarize TotalCostUsd = round(sum(TotalCostUsd), 2), MeterCount = dcount(MeterGuid)
    by MeterCategoryName
| order by TotalCostUsd desc
```

### Tables Data Stored across all subs in service tree
```kql
let tablesDataStoredGuids = MeterMapping_Materialized_Snapshot
| where MeterSubcategoryName == 'Tables' and MeterName has 'Data Stored'
| distinct MeterGuid;
SpendCombinedData_Monthly
| where PaidForServiceOid == 'be843032-68ed-46bf-bb85-803b58fd1235'
| where Timestamp between (datetime(2026-02-01) .. datetime(2026-02-28 23:59:59))
| where MeterGuid in (tablesDataStoredGuids)
| summarize TotalCostUsd = round(sum(CostInUsd), 2), TotalGB = round(sum(TotalResourceUnits), 2)
    by SubscriptionId
| where TotalCostUsd > 0
| order by TotalCostUsd desc
```

### Resource-level breakdown per subscription
```kql
let tablesDataStoredGuids = MeterMapping_Materialized_Snapshot
| where MeterSubcategoryName == 'Tables' and MeterName has 'Data Stored'
| distinct MeterGuid;
SpendCombinedData_Monthly
| where SubscriptionId == '<SUBSCRIPTION_ID>'
| where Timestamp between (datetime(2026-02-01) .. datetime(2026-02-28 23:59:59))
| where MeterGuid in (tablesDataStoredGuids)
| summarize TotalCostUsd = round(sum(CostInUsd), 2), TotalGB = round(sum(TotalResourceUnits), 2)
    by MeterGuid, ARMResourceURI, SourceRegion
| lookup (MeterMapping_Materialized_Snapshot | project MeterGuid, MeterName) on MeterGuid
| project TotalCostUsd, TotalGB, MeterName, SourceRegion,
    StorageAccount = extract('storageaccounts/(.+)$', 1, ARMResourceURI),
    ResourceGroup = extract('resourcegroups/([^/]+)', 1, ARMResourceURI)
| order by TotalCostUsd desc
```

---

## Tiered Block Blob — Hot ZRS Data Stored

### Summary by Subscription (Top 15)

| # | Subscription Name | Subscription ID | Storage (GB) | Cost (USD) |
|---|---|---|---:|---:|
| 1 | ADMS_PROD_GSM | `98b51abf-0086-4304-b540-ce5babea4f1b` | 6,948,187 | $23,494 |
| 2 | ADMS_PROD_WestEurope | `7f3462d8-c994-4d24-b96c-6559a13cdfb2` | 1,703,057 | $5,790 |
| 3 | ADMS_PROD_EastUS | `03ee6c10-b70e-4d18-aeda-34f2aeaeec96` | 865,208 | $2,711 |
| 4 | ADMS_PROD_EastUS2 | `7afb3467-1c65-4528-a959-6cb5f5cdd7a6` | 749,933 | $2,437 |
| 5 | ADMS_PROD_NorthEurope | `f5f84bba-3933-4b91-9e70-d2d69b6b9a13` | 570,967 | $1,856 |
| 6 | ADMS_PROD_MDS | `dbe47f7a-ea80-4719-af1d-4e047d30697d` | 521,899 | $1,765 |
| 7 | ADMS_PROD_CentralUS | `3b020342-7745-4f21-a2d4-ec0454d97413` | 393,567 | $1,279 |
| 8 | ADMS_PROD_AustraliaEast | `e0dc3461-20d3-4e70-ad7a-e23964824afe` | 279,516 | $1,003 |
| 9 | ADMS_PROD_UKSouth | `1c142298-07ef-48e1-92bf-cd55340dbb82` | 229,307 | $775 |
| 10 | ADMS_PROD_SouthCentralUS | `269d7888-3df9-4423-aba1-ef89ae675e78` | 218,195 | $709 |
| 11 | ADMS_PROD_CanadaCentral | `0c46241d-7379-4222-b62d-8d7822ab698b` | 155,103 | $551 |
| 12 | ADMS_PROD_SoutheastAsia | `5a8a2013-e3a2-400e-91b7-aacb31ba73b4` | 148,311 | $534 |
| 13 | ADMS_PROD_BrazilSouth | `b0cf1549-cf72-4a59-955a-2210f517a631` | 88,119 | $506 |
| 14 | EIMS_PROD_GSM | `d48e3636-934d-4246-92c8-7ceb9ab00869` | 124,290 | $418 |
| 15 | ADMS_PROD_JapanEast | `4ab162a0-4516-4159-9ae0-9fa9d3dd5042` | 104,332 | $374 |
| | **TOTAL (all 74 subs)** | | **~15.9 TB** | **~$46,200** |

### Top Storage Accounts by Cost

| # | Storage Account | Subscription | Region | Storage (GB) | Cost (USD) |
|---|---|---|---|---:|---:|
| 1 | hdwesteuropemds | ADMS_PROD_WestEurope | westeurope | 1,401,753 | $4,766 |
| 2 | gsm195330710xt | ADMS_PROD_GSM | eastus2 | 1,299,705 | $4,224 |
| 3 | gsm3449681988xt | ADMS_PROD_GSM | westeurope | 1,099,061 | $3,737 |
| 4 | gsm4055434064xt | ADMS_PROD_GSM | eastus | 704,668 | $2,208 |
| 5 | gsm836223651xt | ADMS_PROD_GSM | centralus | 672,293 | $2,185 |
| 6 | hdmdseastus | ADMS_PROD_EastUS | eastus | 678,687 | $2,126 |
| 7 | gsm1056710396xt | ADMS_PROD_GSM | westus2 | 625,002 | $2,031 |
| 8 | hdmdseastus2 | ADMS_PROD_EastUS2 | eastus2 | 586,501 | $1,906 |
| 9 | hdmdsne | ADMS_PROD_NorthEurope | northeurope | 436,480 | $1,419 |
| 10 | gsm646470156xt | ADMS_PROD_GSM | northeurope | 395,244 | $1,285 |

### By Storage Account Pattern

| Pattern | Description | Storage (TB) | Cost (USD) | % |
|---|---|---:|---:|---:|
| **gsm\*xt** | Geneva Warm Path (monitoring/telemetry) | ~7.0 TB | ~$25,260 | 54.7% |
| **hdmds\*** / **hd\*mds** | Copy Service MDS (diagnostics) | ~4.2 TB | ~$12,300 | 26.6% |
| **transfer\*storage\*** | Copy Service transfer staging | ~0.5 TB | ~$1,360 | 2.9% |
| **prod\*agentmds** | IR Agent MDS | ~0.4 TB | ~$1,100 | 2.4% |
| **prod\*rpmds** | Frontend RP MDS | ~0.2 TB | ~$500 | 1.1% |
| **Other** | Various | ~3.6 TB | ~$5,680 | 12.3% |

### Kusto Query — Hot ZRS Blob Data Stored across service tree
```kql
let blobMeters = MeterMapping_Materialized_Snapshot
| where MeterSubcategoryName == 'Tiered Block Blob' and MeterName == 'Hot ZRS Data Stored'
| distinct MeterGuid;
SpendCombinedData_Monthly
| where PaidForServiceOid == 'be843032-68ed-46bf-bb85-803b58fd1235'
| where Timestamp between (datetime(2026-02-01) .. datetime(2026-02-28 23:59:59))
| where MeterGuid in (blobMeters)
| summarize TotalCostUsd = round(sum(CostInUsd), 2), TotalGB = round(sum(TotalResourceUnits), 2)
    by SubscriptionId, ARMResourceURI, SourceRegion
| project TotalCostUsd, TotalGB, SourceRegion, SubscriptionId,
    StorageAccount = extract('storageaccounts/(.+)$', 1, ARMResourceURI),
    ResourceGroup = extract('resourcegroups/([^/]+)', 1, ARMResourceURI)
| order by TotalCostUsd desc
```

---

## Potential Cost Reduction Opportunities

### Tables Data Stored (~$239K/month)
1. **Data retention / TTL on hdjobstore\*** — If historical job records can be purged, the largest cost driver (~$147K/month) can be significantly reduced.
2. **Task table cleanup** — Evaluate retention policy for task management records (~$65.5K/month).
3. **Redundancy review** — Most accounts use ZRS; validate if all regions require zone redundancy.
4. **datatransfermds** — $3.6K/month in WestUS; review if this data is actively used.

### Tiered Block Blob Hot ZRS Data Stored (~$46K/month)
5. **Geneva Warm Path (GSM) retention** — GSM telemetry accounts are ~$25.3K/month across all regions. Review Geneva data retention policies.
6. **Copy Service MDS (hdmds\*) cleanup** — Diagnostic blob data at ~$12.3K/month. Evaluate if older diagnostic data can be tiered to Cool/Archive or purged.
7. **Transfer staging data** — transfer\*storage accounts at ~$1.4K/month; verify staging data is cleaned up after transfers complete.
