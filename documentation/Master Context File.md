# Leading Goals Report — Master Context File

## Scope

The report combines the published `HR_Metrics` and `AYT_Metrics` semantic models in the **People & Capability** workspace. Authors need Build permission on both sources. [Page Plans](Leading%20Goals%20Report%20Page%20Plans.md) specifies the Scores and Trend pages, their slicers and validation evidence.

Reuse the published measures and applicable source visual filters. AYT Overall Score remains out of scope. The [original build brief](HR%20Metrics%20and%20AYT%20Report%20Build%20Brief.md) records source references, filter requirements and acceptance scenarios.

## Source and period behaviour

HR uses the selected month for workforce measures. AYT resolves the applicable survey wave through its month-to-survey mapping. Several months may show the same survey result. AYT returns blank when no survey applies. Show the survey name or wave where needed to make the observation period clear.

The saved models align on integer `MonthCode` (`YYYYMM`) and `BusinessUnitCode`. Platform is an attribute of Business Unit in both models. The current organisation filters use label-based sync. [Backlog](Backlog.md#active-backlog) tracks the key-based fallback if syncing fails.

## Annual data maintenance

The annual benchmark seed covers 2023–2027. Retain the starter 2027 values until the user receives updates. The user owns CSV maintenance and plans to write the recurring Parquet generator separately. See the [Parquet handoff](handoff_parquet_generator_leading_goals_20261123.md) for the file contract and [Target Extraction Review](Leading%20Goals%20Target%20Extraction%20Review.md) for seed provenance.
