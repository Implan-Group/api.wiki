# Get Region by Id

Returns a single [[Region|Regions]] for an [[Aggregation Scheme|Aggregation Schemes]] and [[Dataset|Datasets]].

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{urid}`

This endpoint retrieves a Region by one of its identifiers.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| datasetId           | route | int  | The `Dataset` to filter by.              |
| urid                | route | str  | The Region's [[HashId|Regions#hashid]] or [[URID|Regions#urid]]. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/region/1/119/yDxXX13pxJ`

#### 📥 Response

> ```json
> {
>     "hashId": "yDxXX13pxJ",
>     "urid": 1012102,
>     "userModelId": null,
>     "description": "Oregon",
>     "modelId": 4877,
>     "modelBuildStatus": "Complete",
>     "employment": 2482433.4324796004,
>     "output": 403857143816.1361,
>     "valueAdded": 232201737262.67773,
>     "aggregationSchemeId": 1,
>     "datasetId": 49,
>     "datasetDescription": "2017",
>     "fipsCode": "41",
>     "provinceCode": null,
>     "m49Code": null,
>     "regionType": "State",
>     "hasAccessibleChildren": false,
>     "regionTypeDescription": "State",
>     "geoId": "41",
>     "isMrioAllowed": true
> }
> ```
