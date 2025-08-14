# Detailed Economic Indicators

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

---

# `GET /api/v1/impact/results/ExportDetailEconomicIndicators/{runId}`

This endpoint returns a `csv` report of the Detailed Economic Indicators for a Impact Analysis.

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

## 🧾Example

#### 📤 Request

> `GET /api/v1/impact/results/ExportDetailEconomicIndicators/17280`

#### 📥 Response

> ```csv
> OriginRegion, DestinationRegion, EventName, IndustryCode, IndustryDescription, ImpactType, Output, Employment, WageAndSalaryEmployment, ProprietorEmployment, EmployeeCompensation, ProprietorIncome, TaxesOnProductionAndImports, OtherPropertyIncome, TagName
> Group 1,2020_24 COUNTIES_WITHIN_NC STATE_17-Nov-2021-Imported-20250807154246 (2020),Event 1 IO-10-50000000000_Adv-SAM-No LPP-No Mar-No Emp-No EC-No PI-No_Edited-No,10,All other crop farming,Direct,59903796826.0,1229111.0,364262.0,864849.0,16456202712.0,9008433456.0,-2809343794.0,-2960752169.0,""
> ```