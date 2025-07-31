# Regions - User's Customized and Combined

These endpoints all return a list of a user's customized and combined [[Regions]].

---
# `GET /api/v1/region/user`

Returns a list of all of the current user's combined and customized Regions.
There are two optional [[Glossary#Query Parameters|Query Params]] that may be used to further filter the Regions:

| Parameter           | Spec  | Type  | Details                                                         |
| ------------------- | ----- | ----- | --------------------------------------------------------------- |
| aggregationSchemeId | query | int❔ | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by. |
| datasetId           | query | int❔ | The [[Datasets\|Data Set Id]] to filter by.                     |

_e.g. `GET /api/v1/region/user?aggregationScheme=1` or `GET /api/v1/region/user?datasetId=119&aggregationSchemeId=1`_

## Example:

### `GET /api/v1/region/user`

```json
// ❗this is only a portion of example data
[
    {
        "hashId": "azd8gdNlPV",
        "urid": null,
        "userModelId": 144785,
        "description": "CrookAndDouglas",
        "modelId": 139496,
        "modelBuildStatus": "Complete",
        "employment": 61618.56323128396,
        "output": 10186053818.207447,
        "valueAdded": 5549120013.722738,
        "aggregationSchemeId": 8,
        "datasetId": 87,
        "datasetDescription": "2021",
        "fipsCode": "41019",
        "provinceCode": null,
        "m49Code": null,
        "regionType": "County",
        "hasAccessibleChildren": false,
        "regionTypeDescription": "County",
        "geoId": "41019",
        "isMrioAllowed": true
    },
]
```

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/user`

Returns a list of all customized and combined user Regions that belong to a specific [[AggregationSchemes|Aggregation Scheme]] and [[Datasets|Dataset]].

| Parameter           | Spec  | Type | Details                                                         |
| ------------------- | ----- | ---- | --------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by. |
| datasetId           | route | int  | The [[Datasets\|Data Set Id]] to filter by.                     |

---

# `GET /api/v1/region/user/{regionId}`

Returns the Regional information about a specific user Region.

| Parameter | Spec  | Type | Details                                               |
| --------- | ----- | ---- | ----------------------------------------------------- |
| regionId  | route | str  | The [[Glossary#HashId\|HashId]] of the user's Region. |