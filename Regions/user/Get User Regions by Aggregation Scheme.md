# Get User Regions by Aggregation Scheme

Returns the authenticated user's [[User Regions]] for an [[Aggregation Scheme|Aggregation Schemes]] and [[Dataset|Datasets]].

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/user`

Returns a list of all customized and combined user Regions that belong to a specific [[Aggregation Scheme|Aggregation Schemes]] and [[Dataset|Datasets]]. Prefer this to [[Get User Regions]]: the unscoped list can answer `503` or time out on accounts with many custom schemes.

| Parameter           | Spec  | Type | Details                                |
| ------------------- | ----- | ---- | -------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by. |
| datasetId           | route | int  | The `Dataset` to filter by.            |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/region/8/87/user`

#### 📥 Response

> ```json
> [
>     {
>         "hashId": "azd8gdNlPV",
>         "urid": null,
>         "userModelId": 144785,
>         "description": "CrookAndDouglas",
>         "modelId": 139496,
>         "modelBuildStatus": "Complete",
>         "employment": 61618.56323128396,
>         "output": 10186053818.207447,
>         "valueAdded": 5549120013.722738,
>         "aggregationSchemeId": 8,
>         "datasetId": 87,
>         "datasetDescription": "2021",
>         "fipsCode": "41019",
>         "provinceCode": null,
>         "m49Code": null,
>         "regionType": "County",
>         "hasAccessibleChildren": false,
>         "regionTypeDescription": "County",
>         "geoId": "41019",
>         "isMrioAllowed": true
>     }
> ]
> ```
