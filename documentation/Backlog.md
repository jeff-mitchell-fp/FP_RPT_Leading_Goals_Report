# Leading Goals Report Backlog

This backlog tracks the work required to build, validate and release the two-page Leading Goals Power BI report. Keep IDs stable when updating items. Move completed work to the completed section with a short evidence note rather than deleting its history.

## Status values

Use `Not started`, `In progress`, `Blocked`, `Ready for validation` or `Complete`.

## Identifier convention

Use local IDs `BL-001` onward. IDs `BL-001` through `BL-018` have been issued;
the next available ID is `BL-019`. Never reuse an issued ID.

## Active backlog

| ID | Priority | Status | Item | Dependencies | Evidence or exit condition |
|---|---|---|---|---|---|
| BL-012 | P1 | Not started | If label-based organisation syncing fails, implement and validate key-based wrappers using `BusinessUnitCode` and `TREATAS`, while retaining the Trend page's month transfer. | BL-007, BL-008, BL-009 | Wrapped measures pass repeated acceptance checks. |
| BL-014 | P1 | Not started | Parked until feedback on the current report: add a Progression page with independent Base Month and Reporting Month selections. Show both values and the change for each reported figure under the same Business Unit and Platform filters. | BL-006 | Verify each endpoint against its source, including the AYT survey wave applicable to each month. Change equals Reporting Month minus Base Month. Percentage measures show change in percentage points. |
| BL-018 | P1 | Not started | Investigate dynamic Business Unit eligibility for report selections. | BL-003, BL-004 | Use total BU Headcount for the applicable month where the [BU reporting threshold](../external_documentation/HR%20Data%20and%20Metrics%20Dictionary.md#minimum-reporting-population-and-privacy) applies. Agree blank handling, Trend behaviour and cross-model sync. Check slicer eligibility and suppression of sensitive results separately before replacing fixed exclusions. |

## Completed

| ID | Completion evidence |
|---|---|
| BL-001 | Both published source models were selected in Power BI Desktop and returned results in the prototype. |
| BL-002 | The saved Leading Goals composite model contains DirectQuery connections to both `HR_Metrics` and `AYT_Metrics`. |
| BL-003 | The user confirmed Desktop slicer acceptance. See [shared controls and evidence](Leading%20Goals%20Report%20Page%20Plans.md#shared-header-and-organisation-controls). |
| BL-004 | The user confirmed Desktop cross-model sync checks. See BL-009 for the blank-result check. |
| BL-005 | The user confirmed Scores checks, including the checks after the Average Score measure switch. See [Scores evidence](Leading%20Goals%20Report%20Page%20Plans.md#scores-page). |
| BL-006 | Report-definition inspection and user screenshots confirmed the layout in [Page Plans](Leading%20Goals%20Report%20Page%20Plans.md). |
| BL-007 | Customer Service NZ results matched for October and September 2026; the user confirmed remaining shared-BU and month checks. |
| BL-008 | The user confirmed matching results for Australia ME, Customer Service AU and the remaining Platform and Full Business scenarios; BU choices narrowed correctly. |
| BL-009 | The user confirmed remaining blank-result and source checks; switching from a populated AYT BU to eCommerce cleared AYT values. |
| BL-010 | The user confirmed the remaining Reporting Month selection and reset checks. |
| BL-011 | Saved slicer filters confirm the [actuals-only Reporting Month list](Leading%20Goals%20Report%20Page%20Plans.md#shared-header-and-organisation-controls). |
| BL-013 | The user confirmed that the published report's intended-viewer access and result check passed. Individual check details were not supplied. |
| BL-015 | The user confirmed Desktop Trend checks. See [Trend evidence](Leading%20Goals%20Report%20Page%20Plans.md#trend-page). |
| BL-016 | The user confirmed the matrix benchmark lookups in Desktop. See [Scores evidence](Leading%20Goals%20Report%20Page%20Plans.md#scores-page). |
| BL-017 | The original 2026–2027 starter Parquet batch was uploaded to SharePoint and refreshed into the model. Read-back verified 1,080 unique rows, 540 per year, for that batch. |

## Working notes

- Record blockers with the affected ID, observed behaviour, attempted recovery and required decision.
