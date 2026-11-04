# Get User Regions

Returns every combined and customized [[User Region|User Regions]] the authenticated user owns.

---

# `GET /api/v1/region/user`

Returns a list of all of the current user's combined and customized Regions.

> [!WARNING]
> On an account with many custom Aggregation Schemes this call can answer `503 Service Unavailable` while IMPLAN rebuilds its region cache, and the first request can take longer than the gateway's 30-second limit. Wait a few minutes and try again, or use [[Get User Regions by Aggregation Scheme]], which is narrower and more reliable.

| Parameter           | Spec  | Type | Details                                                        |
| ------------------- | ----- | ---- | -------------------------------------------------------------- |
| aggregationSchemeId | query | int❔ | The [[Aggregation Scheme Id\|Aggregation Schemes]] to filter by. |
| datasetId           | query | int❔ | The [[Dataset Id\|Datasets]] to filter by.                      |

---

## 🧾 Example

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
>     }
> ]
> ```
