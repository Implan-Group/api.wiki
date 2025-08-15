# Impact - Occupation Averages

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

---

# `GET /api/v1/impact/results/ImpactOccupationAverages/{runId}`

This endpoint returns a `csv` report of the Occupation Results Averages for a Impact Analysis.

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

> `GET /api/v1/impact/results/ImpactOccupationAverages/17289`

#### 📥 Response

> ```csv
> OCC Code,Occupation,Average Wage and Salary Income,Average Supplements to Wages and Salaries,Average Employee Compensation,Average Hours per Year,Average Wage and Salary Income per Hour,Average Supplements to Wages and Salaries per Hour,Average Employee Compensation per Hour
> 11-1000,Top Executives,195884.0,37512.0,233396.0,2307.0,84.0,16.0,101.0
> 11-2000,"Advertising, Marketing, Promotions, Public Relations, and Sales Managers",183771.0,35192.0,218964.0,2173.0,84.0,16.0,100.0
> ```