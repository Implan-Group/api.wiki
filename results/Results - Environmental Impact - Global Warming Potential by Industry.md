# Environmental Impact - Global Warming Potential by Industry

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/34326361603867-Environmental-Results

> [!CAUTION]
> This data is only available for projects using US data.

---

# `GET /api/v1/impact/results/global-warming-potential-by-industry/{runId}`

This endpoint returns a `csv` report of Global Warming Potential by Industry for an Impact Analysis.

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

> `GET /api/v1/impact/results/global-warming-potential-by-industry/17289`

> ```json
> {
>   "dollarYear": 2019,
>   "environmentReleaseString": "2023",
>   "environmentalDataSpecificity": "National"
> }
> ```

#### 📥 Response

> ```csv
> Industry,GWP20,GWP100,GWP1000
> 1 - Oilseed farming,111975360.06969157,124017958.11757669,45972234.19046007
> 2 - Grain farming,137014.83326301308,120511.644132178,36154.71865870891
> 3 - Vegetable and melon farming,5696.424482347501,6343.8785441800965,2149.7822756251967
> ...
> ```