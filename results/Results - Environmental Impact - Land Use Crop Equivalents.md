# Environmental Impact - Land use Crop Equivalents

#### 🔗Links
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

### 📋Filters

| Property                 | Type              | Details                                          |
| ------------------------ | ----------------- | ------------------------------------------------ |
| dollarYear               | int❔             | The `Dollar Year` to filter by.                  |
| environmentReleaseString | str❔             |                                                  |
| environmentName          | str❔             |                                                  |
| environmentCategories    | array[str]        |                                                  |
| industryCode             | int❔             |                                                  |
| regions                  | array[str]        |                                                  |
| impacts                  | array[str or int] | An optional list of `Impact Types` to filter by. |
| groupNames               | array[str]        |                                                  |
| eventNames               | array[str]        |                                                  |
| eventTags                | array[str]        |                                                  |
| naicsAggregationSchemeId | int❔             |                                                  |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/impact/results/land-use-crop-equivalents/17289`

> ```json
> {
>   "dollarYear": 2019,
>   "environmentReleaseString": "2023",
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