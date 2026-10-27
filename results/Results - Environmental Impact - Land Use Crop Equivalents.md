# Results - Environmental Impact - Land Use Crop Equivalents

Exports an impact run's land use, in crop equivalents, as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/34326361603867-Environmental-Results

> [!CAUTION]
> This data is only available for projects using US data.

---

# `GET /api/v1/impact/results/land-use-crop-equivalents/{runId}`

This endpoint returns a `csv` report of Land Use Crop Equivalents by Industry and Impact for an Impact Analysis.

| Parameter | Spec  | Type | Details                          |
| --------- | ----- | ---- | -------------------------------- |
| runId     | route | int  | The analysis run identifier.     |
| body      | body  | json | A specification for the filters. |

### 📋 Filters

| Property                 | Type              | Details                                          |
| ------------------------ | ----------------- | ------------------------------------------------ |
| dollarYear               | int❔             | The `Dollar Year` to filter by.                  |
| environmentReleaseString | str❔             | The environmental data release to report from, such as `2023`. |
| environmentName          | str❔             | An optional filter on the report's environment name. |
| environmentCategories    | array[str]        | An optional filter on the report's environmental categories. |
| industryCode             | int❔             | An optional Industry code to report on. It must be valid in the report's Aggregation Scheme. |
| environmentalDataSpecificity | str❔             | The environmental data specificity (`National` or `Subnational`). `National` is the default. |
| regions                  | array[str]        | An optional list of Regions to include. |
| impacts                  | array[str or int] | An optional list of impact types to include: `Direct`, `Indirect`, and `Induced`. |
| groupNames               | array[str]        | An optional list of Group titles to include. |
| eventNames               | array[str]        | An optional list of Event titles to include. |
| eventTags                | array[str]        | An optional list of Event Tags to include. |
| naicsAggregationSchemeId | int❔             | An optional Aggregation Scheme to report in, in place of the Project's own. Left unset, the Project's scheme is used. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/land-use-crop-equivalents/17289`

> ```json
> {
>     "dollarYear": 2019,
>     "environmentReleaseString": "2023"
> }
> ```

#### 📥 Response

> ```csv
> ImpactType,Industry,AnnualCropEquivalent
> 1 - Direct,1 - Oilseed farming,1613938290.395111
> 1 - Direct,2 - Grain farming,0
> 1 - Direct,3 - Vegetable and melon farming,0
> ...
> ```
