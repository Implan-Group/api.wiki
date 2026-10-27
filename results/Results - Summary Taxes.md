# Results - Summary Taxes

Exports an impact run's Summary Tax results as a CSV file, with a route for United States, Canadian, and International Regions.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

> [!WARNING]
> You must use the correct endpoint for the source [[Regions]] of the Impact or the results may be invalid.

---

# `GET /api/v1/impact/results/SummaryTaxes/{runId}`

- Use this endpoint for US regions.
- The response `csv` will include these columns:
    - GroupName
    - EventName
    - ModelName
    - Impact
    - SubCountyGeneral
    - SubCountySpecialDistricts
    - County
    - State
    - Federal
    - Total

# `GET /api/v1/impact/results/SummaryTaxes/can/{runId}`

- Use this endpoint for Canadian regions. The United States route refuses a Canadian run with `422 Unprocessable Content`.
- The response `csv` will include these columns:
    - GroupName
    - EventName
    - ModelName
    - Impact
    - Federal
    - ProvincialAndTerritorial
    - Local
    - Indigenous
    - CanadaPensionPlan
    - QuebecPensionPlan
    - GeneralGovernmentsTotal
    - TagName
- `GeneralGovernmentsTotal` is already the sum of the other tax columns. Do not add it to them.
- For Canadian data years 2020 and earlier, only `GeneralGovernmentsTotal` is filled in; the other tax columns are `0`.

# `GET /api/v1/impact/results/SummaryTaxes/intl/{runId}`

- Use this endpoint for International regions.
- - The response `csv` will include these columns:
    - GroupName
    - EventName
    - ModelName
    - Impact
    - Total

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

> `GET /api/v1/impact/results/SummaryTaxes/17280`

#### 📥 Response

> ```csv
> GroupName,EventName,ModelName,Impact,SubCountyGeneral,SubCountySpecialDistricts,County,State,Federal,Total,TagName
> Group 2 (2020),Event 4 IO-414-20000000000_Adv-SAM-No LPP-No Mar-No Emp-No EC-No PI-20000000000_Edited-No,South Carolina (2020),1 - Direct,-879482421.0,-2126992263.0,-1435961715.0,-2159013201.0,6991289314.0,389839713.0,""
> ```
