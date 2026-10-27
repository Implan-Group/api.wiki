# Results - Summary Economic Indicators

Exports an impact run's Summary Economic Indicators as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

---

# `GET /api/v1/impact/results/SummaryEconomicIndicators/{runId}`

This endpoint returns a `csv` report of the Summary Economic Indicators for a Impact Analysis.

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

> `GET /api/v1/impact/results/SummaryEconomicIndicators/17280`

#### 📥 Response

> ```csv
> GroupName, EventName, ModelName, Impact, Employment, LaborIncome, ValueAdded, Output, TagName
> Group 2 (2020),Event 4 IO-414-20000000000_Adv-SAM-No LPP-No Mar-No Emp-No EC-No PI-20000000000_Edited-No,South Carolina (2020),1 - Direct,155740.0,32241642330.0,17211263811.0,23220277486.0,""
> ```
