# Environmental Impact - Global Warming Potential by Scope and Time Horizon

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/34326361603867-Environmental-Results

> [!CAUTION]
> This data is only available for projects using US data.

---

# `GET /api/v1/impact/results/global-warming-potential-by-scope-and-time-horizon/{runId}`

This endpoint returns a `csv` report of Global Warming Potential by Scope and Time Horizon for an Impact Analysis.

| Parameter | Spec  | Type | Details                          |
| --------- | ----- | ---- | -------------------------------- |
| runId     | route | int  | The analysis run identifier.     |
| body      | body  | json | A specification for the filters. |

### 📋Filters

| Property                     | Type              | Details                                                                                      |
|------------------------------|-------------------|----------------------------------------------------------------------------------------------|
| dollarYear                   | int❔             | The `Dollar Year` to filter by.                                                              |
| environmentReleaseString     | str❔             |                                                                                              |
| environmentName              | str❔             |                                                                                              |
| environmentCategories        | array[str]        |                                                                                              |
| industryCode                 | int❔             |                                                                                              |
| regions                      | array[str]        |                                                                                              |
| impacts                      | array[str or int] | An optional list of `Impact Types` to filter by.                                             |
| groupNames                   | array[str]        |                                                                                              |
| eventNames                   | array[str]        |                                                                                              |
| eventTags                    | array[str]        |                                                                                              |
| naicsAggregationSchemeId     | int❔             |                                                                                              |
| environmentalDataSpecificity | str               | The environmental data specificity (`National` or `Subnational`). `National` is the default. |

See the comment on the Region Data - Environmental page for more regarding Environmental Data Specificity.
- [[Region Data - Environmental]]

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/impact/results/global-warming-potential-by-scope-and-time-horizon/17289`

> ```json
> {
>   "dollarYear": 2019,
>   "environmentReleaseString": "2023",
>   "environmentalDataSpecificity": "National"
> }
> ```

#### 📥 Response

> ```csv
> Scope,GWP20,GWP100,GWP1000
> Scope 1,110906855.55911593,122834539.30509387,45533552.50581825
> Scope 2,2536.823245715342,3019.704647456361,1476.0983247941645
> Scope 3,13374728.47461494,11087746.997695355,7509300.639347466
> ```