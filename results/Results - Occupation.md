# Results - Occupation

Returns Occupational Results information about an Impact Run.

🔗Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

# `GET /api/v1/impact/results/ImpactOccupation/{runId}`
# `GET /api/v1/region/export/impact-occupation-canada/{runId}`

> [!CAUTION]
> International occupational results are not yet available.

This endpoint returns a `csv` report of the Occupation Results for a Impact Analysis.

| Parameter                  | Spec  | Type              | Details                                                  |
| -------------------------- | ----- | ----------------- | -------------------------------------------------------- |
| runId                      | route | int               | The impact analysis run identifier.                      |
| occupationAggregationLevel | query | int               | The Occupation Aggregation Level (Code-Only) to show.    |
| occupationDataYear         | query | int               | The Occupation Data Year.                                |
| dollarYear                 | query | int               | An optional override for the Dollar Year.                |
| industryCode               | query | int❔ | An optional Industry Code.                               |
| regions                    | query | array[str]        | An optional list of Regions to include. |
| impacts                    | query | array[str or int] | An optional list of impact types to include: `Direct`, `Indirect`, and `Induced`. |
| groupNames                 | query | array[str]        | An optional list of Group titles to include. |
| eventNames                 | query | array[str]        | An optional list of Event titles to include. |
| eventTags                  | query | array[str]        | An optional list of Event Tags to limit the results.     |

> [!NOTE]<br>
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
