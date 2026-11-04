# Results - Environmental Impact - Industry Summary

Exports an impact run's environmental Industry summary as a CSV file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/34326361603867-Environmental-Results

---

# `GET /api/v1/impact/results/EnvironmentIndustrySummary/{runId}`

This endpoint returns a `csv` report of the Environment Category Impact by Industry for a Impact Analysis.

| Parameter | Spec  | Type | Details                          |
| --------- | ----- | ---- | -------------------------------- |
| runId     | route | int  | The analysis run identifier.     |
| body      | body  | json | A specification for the filters. |

> [!CAUTION]
> There is a maximum limit of 5,000 rows returned in this csv. Please add additional filters in order to reduce the number of rows.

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

> `GET /api/v1/impact/results/EnvironmentIndustrySummary/17289`

> ```json
> {
>     "dollarYear": 2019,
>     "environmentReleaseString": "2023",
>     "environmentalDataSpecificity": "National"
> }
> ```

#### 📥 Response

> ```csv
> Industry,Commercial Non-Hazardous Waste Excluding Construction Activities kg,Commercial Non-Hazardous Waste From Construction Activities kg,Commercial RCRA Defined Hazardous Waste kg,Criteria and Hazardous Air Emissions kg,Greenhouse Gases kg,Land Use m2*a,Mineral Extraction kg,Mineral Extraction MJ,Nitrogen and PHosphorous Releases from Agriculture kg,Pesticide Releases kg,Point Source Industrial Releases to Ground kg,Point Source Releases to Water kBq,Point Source Releases to Water kg,Water Withdrawals kg
> 1 - Oilseed farming,109322.0,,74.0,829132.0,8122846.0,288717347.0,,,69452.0,14336.0,,,,3220162276.0
> ```
