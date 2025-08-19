# Get All User Regions

---

# `GET /api/v1/region/user`

Returns a list of all of the current user's combined and customized Regions.

| Parameter           | Spec  | Type  | Details                                                         |
| ------------------- | ----- | ----- | --------------------------------------------------------------- |
| aggregationSchemeId | query | int❔ | The [[Aggregation Schemes\|Aggregation Scheme Id]] to filter by. |
| datasetId           | query | int❔ | The [[Datasets\|Data Set Id]] to filter by.                     |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/region/user`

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
>     },
> ]
> ```
