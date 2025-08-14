# Environmental Impact - Industry Details

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/34326361603867-Environmental-Results

---

# `GET /api/v1/impact/results/EnvironmentImpactIndustryDetails/{runId}`

This endpoint returns a `csv` report of the Detailed Environmental Output by Industry for a Impact Analysis.

| Parameter | Spec  | Type | Details                                   |
| --------- | ----- | ---- | ----------------------------------------- |
| runId     | route | int  | The [[RunImpact\|Impact Run Identifier]]. |
| body      | body  | json | A specification for the filters.          |

> [!CAUTION]
> There is a maximum limit of 5,000 rows returned in this csv. Please add additional filters in order to reduce the number of rows.

### 📋Filters

| Property                 | Type              | Details                                                        |
| ------------------------ | ----------------- | -------------------------------------------------------------- |
| dollarYear               | int❔             | The [[Glossary#Dollar Year]] to filter by.                     |
| environmentReleaseString | str❔             |                                                                |
| environmentName          | str❔             |                                                                |
| environmentCategories    | array[str]        |                                                                |
| industryCode             | int❔             |                                                                |
| regions                  | array[str]        |                                                                |
| impacts                  | array[str or int] | An optional list of [[ImpactType\|Impact Types]] to filter by. |
| groupNames               | array[str]        |                                                                |
| eventNames               | array[str]        |                                                                |
| eventTags                | array[str]        |                                                                |
| naicsAggregationSchemeId | int❔             |                                                                |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/impact/results/EnvironmentImpactIndustryDetails/17289`

> ```json
> {
>   "dollarYear": 2019,
>   "environmentReleaseString": "2023",
> }
> ```

#### 📥 Response

> ```csv
> Environment Name,Environment Unit,Environmental Output,Units per $ of Output
> "Water, fresh",kg,87660646933987.0,58886.0
> Land use,m2*a,1513029006218.0,3443.0
> ```