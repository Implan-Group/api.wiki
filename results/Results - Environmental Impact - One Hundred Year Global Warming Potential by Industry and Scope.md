# Environmental Impact - One Hundred Year Global Warming Potential by Industry and Scope

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/34326361603867-Environmental-Results

> [!CAUTION]
> This data is only available for projects using US data.

---

# `GET /api/v1/impact/results/one-hundred-year-global-warming-potential-by-industry-and-scope/{runId}`

This endpoint returns a `csv` report of 100-Year Global Warming Potential by Industry and Scope for an Impact Analysis.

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

> `GET /api/v1/impact/results/one-hundred-year-global-warming-potential-by-industry-and-scope/17289`

> ```json
> {
>   "dollarYear": 2019,
>   "environmentReleaseString": "2023",
>   "environmentalDataSpecificity": "National"
> }
> ```

#### 📥 Response

> ```csv
> Industry,Scope1,Scope2,Scope3,Total
> 1 - Oilseed farming,122834539.30509387,0,1183418.812482832,124017958.1175767
> 2 - Grain farming,0,0,120511.644132178,120511.644132178
> 3 - Vegetable and melon farming,0,0,6343.878544180095,6343.878544180095
> ...
> ```