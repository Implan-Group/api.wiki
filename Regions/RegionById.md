# Region by Id

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{regionId}`

This endpoint retrieves a Region by one of its identifiers.

| Parameter           | Spec  | Type | Details                                                                                |
| ------------------- | ----- | ---- | -------------------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                        |
| datasetId           | route | int  | The [[Datasets\|Data Set Id]] to filter by.                                            |
| regionId            | route | str  | The [[Glossary#HashId]], [[Glossary#URID]], or [[Glossary#UserModelId]] of the region. |

---

## 🧾Example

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

