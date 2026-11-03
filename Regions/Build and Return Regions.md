# Build and Return Regions

This endpoint provides a way to build and retrieve a list of Region Objects.
Any Regions in the list that have not been built will be.
A list of fully hydrated Region Objects will be returned.

> [!NOTE]
> Each request here counts against the Region Models limit of 5 model builds a minute; reads do not count. A `429 Too Many Requests` means slow down. See [[Home]].

---

# `POST /api/v1/region/build-and-return/{aggregationSchemeId}`

| Parameter           | Spec  | Type | Details                                                                     |
| ------------------- | ----- | ---- | --------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The identifier of the Aggregation Scheme.                                   |
| body                | body  | str  | A list of `Regional Identifiers` for all the Regions to build and retrieve. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/region/build-and-return/14`

> ```json
> [
>     "8qaGd873bX"
> ]
> ```

#### 📥 Response

> ```json
> [
>     {
>         "hashId": "8qaGd873bX",
>         "urid": 1910232,
>         "userModelId": null,
>         "modelId": 309774,
>         "description": "Marion County, OR",
>         "modelBuildStatus": "Complete",
>         "employment": 222849.049,
>         "output": 41583785154.987,
>         "valueAdded": 24739800675.774,
>         "isCustomized": false,
>         "isCombined": false,
>         "regionType": "County",
>         "datasetId": 124,
>         "datasetDescription": "2024",
>         "parentRegionIds": [
>             {
>                 "regionType": "Msa",
>                 "hashId": "EgxYRY43av",
>                 "urid": 1862993
>             },
>             {
>                 "regionType": "State",
>                 "hashId": "Rgxp47ZPxK",
>                 "urid": 1860086
>             }
>         ],
>         "isMrioAllowed": true,
>         "isCustomizable": true,
>         "isCombinable": true,
>         "hasAccess": true,
>         "hasAccessibleChildren": false,
>         "regionTypeDescription": "County",
>         "regionTypeSort": 3,
>         "geoId": "41047",
>         "congressionalSession": null
>     }
> ]
> ```
