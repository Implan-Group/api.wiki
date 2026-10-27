# Results - Estimated Growth Percentage

Exports an impact run's Estimated Growth Percentage results as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

---

# `GET /api/v1/impact/results/EstimatedGrowthPercentage/{runId}`

This endpoint returns a `csv` report of the Estimated Growth Percentages for a Impact Analysis.

> [!WARNING]
> This is a `GET` that requires a JSON body. Unlike the other CSV reports, its filters go in the body, not on the query string, and all five lists must be present: send `[]` for no filter.

| Parameter | Spec  | Type | Details                                                     |
| --------- | ----- | ---- | ----------------------------------------------------------- |
| runId     | route | int  | The impact analysis run identifier.                         |
| body      | body  | json | Required. An `Impact Results Export Request` object (below). |

| Property   | Type       | Details                                                                                                  |
| ---------- | ---------- | -------------------------------------------------------------------------------------------------------- |
| dollarYear | int❔       | The `Dollar Year` the results are expressed in. Left unset, your account's dollar-year preference is used. |
| regions    | array[str] | Required; `[]` for no filter. Regions to include, with the data year: `Oregon (2024)`.                   |
| impacts    | array[str] | Required; `[]` for no filter. Impact types to include: `Direct`, `Indirect`, and `Induced`.              |
| groupNames | array[str] | Required; `[]` for no filter. Groups to include, with the data year.                                     |
| eventNames | array[str] | Required; `[]` for no filter. Event titles to include.                                                   |
| eventTags  | array[str] | Required; `[]` for no filter. Event Tags to include.                                                     |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/EstimatedGrowthPercentage/17289`

> ```json
> {
>     "dollarYear": 2024,
>     "regions": [],
>     "impacts": [],
>     "groupNames": [],
>     "eventNames": [],
>     "eventTags": []
> }
> ```

#### 📥 Response

> ```csv
> Display Code,Display Description,Industry Total Output,Impact Output,Estimated Growth Percentage
> 10,All other crop farming,453067431.0,108366766844.0,23918.0
> 414,Air transportation,758777110.0,42609263470.0,5615.0
> ```
