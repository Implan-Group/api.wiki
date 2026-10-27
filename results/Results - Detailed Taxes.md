# Results - Detailed Taxes

Exports an impact run's Detailed Tax results as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

---

# `GET /api/v1/impact/results/DetailedTaxes/{runId}`

This endpoint returns a `csv` report of the Detailed Tax Results for a Impact Analysis.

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

> `GET /api/v1/impact/results/DetailedTaxes/17280`

#### 📥 Response

> ```csv
> GroupName, EventName, ModelName, TaxSplitDescription, ImpactType, TransferCode, TransferDescription, PayingTypeCode, PayingTypeDescription, Value, TagName
> Group 1 (2020),Event 1 IO-10-50000000000_Adv-SAM-No LPP-No Mar-No Emp-No EC-No PI-No_Edited-No,2020_24 COUNTIES_WITHIN_NC STATE_17-Nov-2021-Imported-20250807154246 (2020),Federal,Direct,15014,Social Insurance Tax- Employee Contribution,5001,Employee Compensation,911025703.0,""
> ```
