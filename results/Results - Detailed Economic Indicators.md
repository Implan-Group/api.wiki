# Results - Detailed Economic Indicators

Exports an impact run's Detailed Economic Indicators as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

---

# `GET /api/v1/impact/results/ExportDetailEconomicIndicators/{runId}`

This endpoint returns a `csv` report of the Detailed Economic Indicators for a Impact Analysis.

| Parameter | Spec  | Type              | Details                                                  |
| --------- | ----- | ----------------- | -------------------------------------------------------- |
| runId     | route | int               | The impact analysis run identifier.                      |
| year      | query | int❔              | The `Dollar Year` the results are expressed in. Left unset, your account's dollar-year preference is used, so set it to keep results comparable. |
| regions   | query | array[str]❔       | Regions to include, written as the report shows them, with the data year: `Oregon (2024)`, not `Oregon`. A value that matches nothing answers `400` naming it. |
| impacts   | query | array[str]❔       | Impact types to include: `Direct`, `Indirect`, and `Induced`. |
| groups    | query | array[str]❔       | Groups to include, written as the report's GroupName column shows them, with the data year. |
| events    | query | array[str]❔       | Event titles to include. |
| eventTags | query | array[str]❔       | An optional list of Event Tags to limit the results.     |

A list parameter repeats once per value, such as `impacts=Direct&impacts=Indirect`, rather than joining the values with commas.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/ExportDetailEconomicIndicators/17280`

#### 📥 Response

> ```csv
> OriginRegion, DestinationRegion, EventName, IndustryCode, IndustryDescription, ImpactType, Output, Employment, WageAndSalaryEmployment, ProprietorEmployment, EmployeeCompensation, ProprietorIncome, TaxesOnProductionAndImports, OtherPropertyIncome, TagName
> Group 1,2020_24 COUNTIES_WITHIN_NC STATE_17-Nov-2021-Imported-20250807154246 (2020),Event 1 IO-10-50000000000_Adv-SAM-No LPP-No Mar-No Emp-No EC-No PI-No_Edited-No,10,All other crop farming,Direct,59903796826.0,1229111.0,364262.0,864849.0,16456202712.0,9008433456.0,-2809343794.0,-2960752169.0,""
> ```
