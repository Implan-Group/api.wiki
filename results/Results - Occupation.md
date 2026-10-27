# Results - Occupation

Returns Occupational Results information about an Impact Run.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

---

# `GET /api/v1/impact/results/ImpactOccupation/{runId}`

> [!CAUTION]
> International occupational results are not yet available.

This endpoint returns a `csv` report of the Occupation Results for a Impact Analysis.

| Parameter                  | Spec  | Type              | Details                                                  |
| -------------------------- | ----- | ----------------- | -------------------------------------------------------- |
| runId                      | route | int               | The impact analysis run identifier.                      |
| occupationAggregationLevel | body  | int               | The Occupation Aggregation Level, by code. United States: 1 Total, 2 Major, 3 Minor, 4 Broad, 5 Detail. Canada: 1 Broad, 2 Major, 3 SubMajor, 4 Minor, 5 UnitGroup. |
| occupationDataYear         | body  | int               | The Occupation Data Year.                                |
| dollarYear                 | body  | int               | An optional override for the Dollar Year.                |
| industryCode               | body  | int❔             | An optional Industry Code.                               |
| regions                    | body  | array[str]        | The Regions to include, such as `Oregon (2024)`. Send `[]` for all. |
| impacts                    | body  | array[str or int] | The impact types to include: `Direct`, `Indirect`, and `Induced`. Send `[]` for all. |
| groupNames                 | body  | array[str]        | The Group titles to include. Send `[]` for all. |
| eventNames                 | body  | array[str]        | The Event titles to include. Send `[]` for all. |
| eventTags                  | body  | array[str]        | The Event Tags to include. Send `[]` for all. |

> [!NOTE]
> **CANADA**: Use `/api/v1/impact/results/ImpactOccupationCanada/{runId}`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/ImpactOccupation/17289`
> ```json
> {
>     "occupationAggregationLevel": 3,
>     "occupationDataYear": 2023,
>     "dollarYear": 2026,
>     "industryCode": null,
>     "regions": [],
>     "impacts": [],
>     "groupNames": [],
>     "eventNames": [],
>     "eventTags": []
> }
> ```

#### 📥 Response

> ```csv
> Occ Code,Occupation,Wage and Salary Employment,Wage and Salary Income,Supplements to Wages and Salaries,Employee Compensation,Hours Worked
> 11-1000,Top Executives,0.34499457483717816,46933.03465063952,9638.88278338825,56571.91743402777,755.1761389792357
> 11-2000,"Advertising, Marketing, Promotions, Public Relations, and Sales Managers",0.09772435348580188,15910.310627336547,2816.6909513006476,18727.00157863719,213.77796184351482
> 11-3000,Operations Specialties Managers,0.1394353108916731,23538.642430128315,4236.672221064389,27775.31465119272,298.1080839808153
> 11-9000,Other Management Occupations,0.1669836311720552,17045.13865392882,3528.986222319137,20574.124876247977,341.78228790032165
> ```
