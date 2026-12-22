# Leading Goals Report — Page Plans

## Purpose and authority

This file owns the current page specifications, visual bindings, report-local
interactions and scoped report validation for the Leading Goals Report.

See [Master Context](Master%20Context%20File.md) for report-wide requirements
and [Backlog](Backlog.md) for completion and viewer access.

## Report identity and page inventory

**Report display name:** Leading Goals Report

**Canvas:** 1280 × 720 pixels.

| Order | Page | Purpose |
|---:|---|---|
| 1 | Scores | Current reporting-month Score, Target and Leading Goal for the active metric catalog. |
| 2 | Trend | Monthly Score, Target and Leading Goal for one selected catalog measure. |

## Shared header and organisation controls

Both pages use a 95-pixel black header with:

- `Leading Goals Report` in white 12pt text.
- The page name in white bold 20pt text below the report name.
- Selected Platform and Business Unit header values where present.
- The white Fisher & Paykel logo at the upper-right.

Both pages expose HR-bound Platform, Business Unit and Reporting Month
slicers. Hidden AYT-bound counterparts remain in the corresponding sync groups
so each source model receives the selection through its own dimension.

| Control | Visible field | Hidden counterpart | Intended behaviour |
|---|---|---|---|
| Platform | `dim_HR_BusinessUnit[Platform]` | `dim_AYT_BusinessUnit[Platform]` | Clearable. Excludes China ME from choices and filters results in both source contexts. |
| Business Unit | `dim_HR_BusinessUnit[BusinessUnitName]` | `dim_AYT_BusinessUnit[BusinessUnitName]` | Clearable. Excludes the Business Units listed below. |
| Reporting Month | `dim_HR_Calendar[CalMonthYear]` | `dim_AYT_Calendar[CalMonthYear]` | Strict single-select. |

The visible and hidden Business Unit slicers exclude:

- `Carbon Zero and R&D`
- `Distributor China`
- `Distributor EU`
- `Distributor IR`
- `Fisher & Paykel Technologies`
- `Fisher & Paykel Technologies - China`
- `Global Commercial`
- `Legal`
- `Manufacturing MX`

The organisation filters limit slicer choices while preserving the unfiltered
Full Business and Platform calculation scopes. The saved definition contains
the nine exclusions on all four Business Unit slicers. In Desktop, the user
confirmed the Technologies exclusions, matching figures after the Distributor EU,
Distributor China, Manufacturing MX and China ME exclusions, and the absence of
Carbon Zero and R&D and Legal on both pages. The user reported publishing the
updated report. See BL-018 for dynamic eligibility.

Both visible Reporting Month slicers and Trend's Chart Date Range use HR
`HasActuals = TRUE` and `CalYear >= 2023`. The source retains earlier history.
Target availability imposes no upper bound. The user confirmed the lower bound
in Desktop.

## Metric and period behaviour

The report uses the active rows in `Leading Goals Metric Catalog`. Page visuals
use catalog status and `_LG Show Row` rather than a hard-coded visible-row
count. The catalog owns the changing metric inventory, Shared Imperative,
Goal Statement, display order, score type and AYT item mapping.

`Score` dispatches the selected catalog row to its published HR or AYT measure.
Average Score uses the AYT source model's `Avg Score`. AYT question rows retain
the catalog item code and approved score type.

`Target` and `Leading Goal` use the selected metric, calendar year and resolved
organisation scope to read the annual target table. Scope resolves to an
explicitly selected Business Unit, then a selected Platform, then Full Business
when both slicers are clear. The measures display as one-decimal percentages.

## Scores page

### Page specification

The page contains the shared header and organisation controls followed by one
matrix across the main content area.

| Matrix role | Binding |
|---|---|
| Row 1 | `Leading Goals Metric Catalog[SharedImperative]` |
| Row 2 | `Leading Goals Metric Catalog[GoalStatement]` |
| Row 3 | `Leading Goals Metric Catalog[DisplayName]` |
| Value 1 | `_LG_Measures[Score]`, displayed as Current |
| Value 2 | `_LG_Measures[Target]` |
| Value 3 | `_LG_Measures[Leading Goal]` |

The matrix applies catalog `Status`, `_LG Show Row` and row-field filters. The
header includes `_Selected Platform Name` and `_Selected BU Name` cards.

Two earlier AYT question tables remain hidden in the report definition. They
are not part of the visible Scores layout and should not be treated as current
page requirements.

### Evidence and limits

- The user confirmed the Business Unit, Platform and Full Business Target and
  Leading Goal lookups in Desktop.
- All ten Target and Leading Goal pairs for Customer Service NZ in October 2026
  matched the Parquet source.
- Report-definition matrix bindings and filters were inspected on 24 November 2026.
- The user confirmed Scores comparisons and Desktop checks following the
  `Avg Score` switch and reported publishing the updated model and report.
  The AYT source report lacked a BU-level Average Score comparison, and
  case-level Average Score results were not supplied.

## Trend page

### Page specification

The page contains:

- The shared header and organisation controls.
- A Between slicer on `dim_HR_Calendar[MonthStartDate]`, headed **Chart Date
  Range**, with the slider hidden.
- One wide, single-select **Measure** dropdown on
  `Leading Goals Metric Catalog[DisplayName]`, filtered by `_LG Show Row = 1`.
- A **Reporting Month Score** card bound to `_LG_Measures[Score]`.
- A monthly line chart using `dim_HR_Calendar[CalMonthYearShort]` on the axis
  and `_LG_Measures[Trend Score]`, `_LG_Measures[Target]` and
  `_LG_Measures[Leading Goal]` as the series.
- A note explaining that AYT results may repeat across months covered by the
  same survey wave.

### Measure and period behaviour

`Trend Score` reads the month on the HR chart axis. HR catalog measures use
that month directly. For AYT catalog measures, `TREATAS` passes the axis
`MonthCode` to `dim_AYT_Calendar[MonthCode]`, allowing the source measure to
resolve the applicable survey wave for each point.

The Reporting Month and Chart Date Range are intentionally independent:

- Reporting Month filters the snapshot card and does not filter the trend chart
  or Chart Date Range.
- Chart Date Range filters the trend chart and does not filter the Reporting
  Month slicers or snapshot card.
- Platform and Business Unit filter both the snapshot card and trend chart.
- Measure filters both the snapshot card and trend chart while leaving the
  organisation and period controls unchanged.
- Chart selections do not alter the slicers or snapshot card.

Target and Leading Goal are evaluated for each axis month's calendar year.
Months outside the available annual target data can display Score without a
Target or Leading Goal.

### Evidence and limits

- The user supplied a Desktop screenshot showing Score, Target and Leading Goal
  rendered together and confirmed the final selector design.
- After the user reported refreshing the model, the user confirmed the Finance
  Purpose, Values & Strategy Trend screenshot: Target was 65% in 2023, 87% in
  2024 and 65% in 2025–2026; Leading Goal remained 90%. This validates that
  selection's annual Target transitions only.
- Report-definition bindings, visual filters and explicit interactions were inspected on
  24 November 2026.
- The user confirmed in Desktop that Reporting Month and Chart Date Range remain
  independent, and switching representative HR and AYT measures preserves the
  selected Business Unit and dates after applying the lower bound.
- Finance Voluntary Turnover Rolling 12 for January 2023 matched the HR source
  at 12.6% in both the Reporting Month Score card and chart point.
- The user confirmed remaining Trend source comparisons, annual-line and
  interaction checks, including Desktop checks after the `Avg Score` switch.
  Case-level details were not supplied.

