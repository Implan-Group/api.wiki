# Get Region by Id

Returns a single [[Region|Regions]] for an [[Aggregation Scheme|Aggregation Schemes]] and [[Dataset|Datasets]].

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{urid}`

This endpoint retrieves a Region by one of its identifiers.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| datasetId           | route | int  | The `Dataset` to filter by.              |
| urid                | route | str  | The Region's [[HashId\|Regions#hashid]] or [[URID\|Regions#urid]]. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/region/14/124/Rgxp47ZPxK`

#### 📥 Response

> ```json
> {
>     "hashId": "Rgxp47ZPxK",
>     "urid": 1860086,
>     "userModelId": null,
>     "description": "Oregon",
>     "modelId": 306900,
>     "modelBuildStatus": "Complete",
>     "employment": 2744673.054,
>     "output": 585965363088.528,
>     "valueAdded": 332944813453.39,
>     "aggregationSchemeId": 14,
>     "datasetId": 124,
>     "datasetDescription": "2024",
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
