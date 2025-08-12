# Summary Taxes Export

These endpoints return a `csv` report of the Summary Tax Results for an Impact Analysis.

https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

> [!WARNING]
> You must use the correct endpoint for the source Region(s) of the Impact or the results may be invalid.

---

## Request

| Region        | Endpoint                                               |
| ------------- | ------------------------------------------------------ |
| United States | `GET /api/v1/impact/results/SummaryTaxes/{runId}`      |
| Canada        | `GET /api/v1/impact/results/SummaryTaxes/can/{runId}`  |
| International | `GET /api/v1/impact/results/SummaryTaxes/intl/{runId}` |

| Parameter | Spec  | Type              | Details                                                                |
| --------- | ----- | ----------------- | ---------------------------------------------------------------------- |
| runId     | route | int               | The [[RunImpact\|Impact Run Identifier]].                              |
| year      | query | int               | An optional override for the [[Glossary#Dollar Year]].                 |
| regions   | query | array[str]        |                                                                        |
| impacts   | query | array[str or int] | An optional list of [[ImpactType\|Impact Types]] to limit the results. |
| groups    | query | array[str]        |                                                                        |
| events    | query | array[str]        |                                                                        |
| eventTags | query | array[str]        | An optional list of Event Tags to limit the results.                   |

---

## Response

- For US and Canadian projects, the CSV will include the following columns:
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
- For International projects, the CSV will include only these columns:
    - GroupName
    - EventName
    - ModelName
    - Impact
    - Total

---

## Example

### `GET /api/v1/impact/results/SummaryTaxes/17280`

```csv
# This is only a portion of example data
GroupName,EventName,ModelName,Impact,SubCountyGeneral,SubCountySpecialDistricts,County,State,Federal,Total,TagName
Group 2 (2020),Event 4 IO-414-20000000000_Adv-SAM-No LPP-No Mar-No Emp-No EC-No PI-20000000000_Edited-No,South Carolina (2020),1 - Direct,-879482421.0,-2126992263.0,-1435961715.0,-2159013201.0,6991289314.0,389839713.0,""
```