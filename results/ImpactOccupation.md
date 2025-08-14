# Impacts - Occupation

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

---

# `GET /api/v1/impact/results/ImpactOccupation/{runId}`

This endpoint returns a `csv` report of the Occupation Results for a Impact Analysis.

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

> `GET /api/v1/impact/results/ImpactOccupation/17289`

#### 📥 Response

> ```csv
> Occ Code,Occupation,Wage and Salary Employment,Wage and Salary Income,Supplements to Wages and Salaries,Employee Compensation,Hours Worked
> 11-1000,Top Executives,0.0,1739.0,333.0,2072.0,20.0
> 11-2000,"Advertising, Marketing, Promotions, Public Relations, and Sales Managers",0.0,995.0,190.0,1186.0,11.0
> ```