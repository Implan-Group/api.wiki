# Regions - Top Level

Returns the top-level [[Region|Regions]] for an [[Aggregation Scheme|Aggregation Schemes]] and [[Dataset|Datasets]].

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}`

This endpoint returns all of the top-level (largest grouping geographically) Regions that are available for a given [[Aggregation Schemes]] and [[Datasets]].

| Parameter           | Spec  | Type | Details                                |
| ------------------- | ----- | ---- | -------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by. |
| datasetId           | route | int  | The `Dataset` to filter by.            |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/region/14/124`

#### 📥 Response

> ```json
> {
>     "hashId": "ANb3mLyAxe",
>     "urid": 1861921,
>     "userModelId": null,
>     "description": "United States (US Totals)",
>     "modelId": 306791,
>     "modelBuildStatus": "Complete",
>     "employment": 218818956.72,
>     "output": 50474268245671.195,
>     "valueAdded": 29298013999999.99,
>     "aggregationSchemeId": 14,
>     "datasetId": 124,
>     "datasetDescription": "2024",
>     "fipsCode": null,
>     "provinceCode": null,
>     "m49Code": "840",
>     "regionType": "Country",
>     "hasAccessibleChildren": false,
>     "regionTypeDescription": "Country",
>     "geoId": "840",
>     "isMrioAllowed": false
> }
> ```
