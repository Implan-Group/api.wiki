# Results - Environmental Impact - Global Warming Potential by Industry

Exports an impact run's Global Warming Potential by Industry as a CSV file.

#### 🔗 Links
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

### 📋 Filters

| Property                     | Type              | Details                                                                                      |
|------------------------------|-------------------|----------------------------------------------------------------------------------------------|
| dollarYear                   | int❔             | The `Dollar Year` to filter by.                                                              |
| environmentReleaseString     | str❔             | The environmental data release to report from, such as `2023`. |
| environmentName              | str❔             | An optional filter on the report's environment name. |
| environmentCategories        | array[str]        | An optional filter on the report's environmental categories. |
| industryCode                 | int❔             | An optional Industry code to report on. It must be valid in the report's Aggregation Scheme. |
| regions                      | array[str]        | An optional list of Regions to include. |
| impacts                      | array[str or int] | An optional list of impact types to include: `Direct`, `Indirect`, and `Induced`. |
| groupNames                   | array[str]        | An optional list of Group titles to include. |
| eventNames                   | array[str]        | An optional list of Event titles to include. |
| eventTags                    | array[str]        | An optional list of Event Tags to include. |
| naicsAggregationSchemeId     | int❔             | An optional Aggregation Scheme to report in, in place of the Project's own. Left unset, the Project's scheme is used. |
| environmentalDataSpecificity | str               | The environmental data specificity (`National` or `Subnational`). `National` is the default. |

See the comment on the Region Data - Environmental page for more regarding Environmental Data Specificity.
- [[Region Data - Environmental]]

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/global-warming-potential-by-industry/17289`

> ```json
> {
>     "dollarYear": 2019,
>     "environmentReleaseString": "2023",
>     "environmentalDataSpecificity": "National"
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
