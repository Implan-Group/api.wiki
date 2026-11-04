# Regional Children

This endpoint returns all Child Regions (sub-regions under the [[Regions - Top Level]]) that are available for a given [[Aggregation Schemes]] and [[Datasets]].

> [!NOTE]
> There is an optional [[Get Region Types]] filter that can limit the returned Region Types.
> This applies to the returned child regions, not a specified top-level region.
> _e.g. If a State's HashId is provided and `regionTypeFilter=zipcode` is specified, what is returned will be all the zip Regions that belong to that State._

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/children`

| Parameter           | Spec  | Type | Details                                                        |
| ------------------- | ----- | ---- | -------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Schemes]] to filter by.                      |
| datasetId           | route | int  | The [[Datasets]] to filter by.                                 |
| regionTypeFilter    | query | str❔ | An optional filter to limit the [[Get Region Types]] returned. |

---

## 🧾 Example

This retrieves a list of all MSAs in the US for Aggregation Scheme 14, Dataset 124 (2024). The response shows one of them.

#### 📤 Request

> `GET /api/v1/region/14/124/children?regionTypeFilter=Msa`

#### 📥 Response

> ```json
> [
>     {
>         "hashId": "Yzaw1993VQ",
>         "urid": 1866112,
>         "userModelId": null,
>         "description": "Portland-Vancouver-Hillsboro, OR-WA MSA",
>         "modelId": 316787,
>         "modelBuildStatus": "Complete",
>         "employment": 1711627.651,
>         "output": 400791798882.631,
>         "valueAdded": 231733321980.001,
>         "aggregationSchemeId": 14,
>         "datasetId": 124,
>         "datasetDescription": "2024",
>         "fipsCode": null,
>         "provinceCode": null,
>         "m49Code": null,
>         "regionType": "Msa",
>         "hasAccessibleChildren": true,
>         "regionTypeDescription": "MSA",
>         "geoId": null,
>         "isMrioAllowed": true
>     }
> ]
> ```

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{urid}/children`

| Parameter           | Spec  | Type | Details                                                                    |
| ------------------- | ----- | ---- | -------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Schemes]] to filter by.                                  |
| datasetId           | route | int  | The [[Datasets]] to filter by.                                             |
| urid                | route | str  | The [[HashId\|Regions#hashid]] or [[URID\|Regions#urid]] of the Region to get the children of. |
| regionTypeFilter    | query | str❔ | An optional filter to limit the [[Get Region Types]] returned.             |

---

## 🧾 Example

Without a filter this returns the Region's direct children: a state's counties, MSAs, and congressional districts. A `regionTypeFilter` of `Zipcode` returns the state's ZIP codes instead.

This retrieves a list of all counties (`regionTypeFilter`) in Oregon (`Rgxp47ZPxK` is the HashId for Oregon in Aggregation Scheme 14, Dataset 124). The response shows one of them.

#### 📤 Request

> `GET /api/v1/region/14/124/Rgxp47ZPxK/children?regionTypeFilter=County`

#### 📥 Response

> ```json
> [
>     {
>         "hashId": "W9b16q1wV5",
>         "urid": 1909643,
>         "userModelId": null,
>         "description": "Grant County, OR",
>         "modelId": 309056,
>         "modelBuildStatus": "Complete",
>         "employment": 4009.809,
>         "output": 604364541.169,
>         "valueAdded": 356432928.352,
>         "aggregationSchemeId": 14,
>         "datasetId": 124,
>         "datasetDescription": "2024",
>         "fipsCode": "41023",
>         "provinceCode": null,
>         "m49Code": null,
>         "regionType": "County",
>         "hasAccessibleChildren": true,
>         "regionTypeDescription": "County",
>         "geoId": "41023",
>         "isMrioAllowed": true
>     }
> ]
> ```
