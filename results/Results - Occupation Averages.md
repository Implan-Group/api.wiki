# Results - Occupation Averages

Exports an impact run's per-occupation averages as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

---

# `GET /api/v1/impact/results/ImpactOccupationAverages/{runId}`

> [!NOTE]
> This endpoint supports US and Canadian Impacts.

> [!CAUTION]
> International occupational results are not yet available.

This endpoint returns a `csv` report of the Occupation Averages for a Impact Analysis.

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
> **CANADA**: Use `/api/v1/impact/results/ImpactOccupationAveragesCanada/{runId}`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/ImpactOccupationAverages/17289`
> ```json
> {
>     "occupationAggregationLevel": 3,
>     "occupationDataYear": 2023,
>     "dollarYear": 2023,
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
> OCC Code,Occupation,Average Wage and Salary Income,Average Supplements to Wages and Salaries,Average Employee Compensation,Average Hours per Year,Average Wage and Salary Income per Hour,Average Supplements to Wages and Salaries per Hour,Average Employee Compensation per Hour
> 11-1000,Top Executives,129350.43900760927,26584.134814157722,155934.57382176688,2188.9507663581226,59.09243871337348,12.144692892470673,71.23713160584411
> 11-2000,"Advertising, Marketing, Promotions, Public Relations, and Sales Managers",154994.97855096878,27436.83336513687,182431.81191610583,2187.56076881669,70.85287904244585,12.542203972682408,83.39508301512834
> 11-3000,Operations Specialties Managers,160453.39755008527,28869.999488412013,189323.39703849753,2137.966933013229,75.04952254988521,13.503482697799692,88.55300524768502
> 11-9000,Other Management Occupations,96923.27432925963,20077.554439195737,117000.82876845509,2046.8011475218216,47.353537223980034,9.809235481182318,57.16277270516222
> ...
> ```
