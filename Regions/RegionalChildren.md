# Regional Children

This endpoint returns all Child Regions (sub-regions under the [[RegionsTopLevel|Top Level Region]]) that are available for a given [[AggregationSchemes|Aggregation]] and [[Datasets|Data Set]].
There is an optional [[RegionTypes]] filter that can limit the returned Region Types. Note that this applies to the returned child regions, not any specified top-level region.
_e.g. If a State's HashId is provided and `regionType=zipcode` is specified, what is returned will be all the zip Regions that belong to that State._

---
# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/children`

| Parameter           | Type | Details                                                         |
| ------------------- | ---- | --------------------------------------------------------------- |
| aggregationSchemeId | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by. |
| datasetId           | int  | The [[Datasets\|Data Set Id]] to filter by.                     |

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/children?regionTypeFilter={regionType}`

| Parameter           | Type | Details                                                         |     |
| ------------------- | ---- | --------------------------------------------------------------- | --- |
| aggregationSchemeId | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by. |     |
| datasetId           | int  | The [[Datasets\|Data Set Id]] to filter by.                     |     |
| regionType          | str  | The [[RegionTypes\|Region Types]] to return.                    |     |

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{regionId}/children`


| Parameter           | Type       | Details                                                                                              |     |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------- | --- |
| aggregationSchemeId | int        | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                                      |     |
| datasetId           | int        | The [[Datasets\|Data Set Id]] to filter by.                                                          |     |
| regionId            | str or int | The [[Glossary#HashId\|HashId]] or the [[Glossary#URID\|URID]] of the Region to get the children of. |     |

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{regionId}/children?regionTypeFilter={regionType}`

| Parameter           | Type       | Details                                                                                              |     |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------- | --- |
| aggregationSchemeId | int        | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                                      |     |
| datasetId           | int        | The [[Datasets\|Data Set Id]] to filter by.                                                          |     |
| regionId            | str or int | The [[Glossary#HashId\|HashId]] or the [[Glossary#URID\|URID]] of the Region to get the children of. |     |
| regionType          | str        | The [[RegionTypes\|Region Types]] to return.                                                         |     |

---

## Example:

### `GET /api/v1/region/1/119/children?regionTypeFilter=MSA`

This retrieves a list of all MSAs in the US for Agg Scheme 1, Dataset 119.

```json
// ❗this is only a portion of example data
[
    {
        "hashId": "ZvbmjQedV5",
        "urid": 1799003,
        "userModelId": null,
        "description": "Sacramento-Roseville-Folsom, CA MSA",
        "modelId": null,
        "modelBuildStatus": "NotBuilt",
        "employment": 1388879.2678120749,
        "output": 226051177324.2555,
        "valueAdded": 145530246894.56323,
        "aggregationSchemeId": 1,
        "datasetId": 119,
        "datasetDescription": "2019",
        "fipsCode": null,
        "provinceCode": null,
        "m49Code": null,
        "regionType": "Msa",
        "hasAccessibleChildren": true,
        "regionTypeDescription": "MSA",
        "geoId": null,
        "isMrioAllowed": true
    },
```

---

### `GET /api/v1/region/1/119/yDxXX13pxJ/children?regionTypeFilter=county`

This retrieves a list of all counties (`regionTypeFilter`) in Oregon (`yDxXX13pxJ` is the HashId for Oregon in Agg Scheme 1, Dataset 119).

```json
// ❗this is only a portion of example data
[
    {
        "hashId": "BzxjKk66aN",
        "urid": 1459068,
        "userModelId": null,
        "description": "Grant County, OR",
        "modelId": 6894,
        "modelBuildStatus": "Complete",
        "employment": 3721.6898730218522,
        "output": 424214119.5694142,
        "valueAdded": 229078232.46002346,
        "aggregationSchemeId": 1,
        "datasetId": 49,
        "datasetDescription": "2017",
        "fipsCode": "41023",
        "provinceCode": null,
        "m49Code": null,
        "regionType": "County",
        "hasAccessibleChildren": true,
        "regionTypeDescription": "County",
        "geoId": "41023",
        "isMrioAllowed": true
    },
```
