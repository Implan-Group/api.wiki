# Regions

Not all economic models are built by default. Sometimes you may want to create a customized region, or combine several non-overlapping regions together to emulate a single economic region.


---

## `Region` Model

All of the Regional endpoints return a single Region or list of Regions in json format, every Region has these fields:


| Property              | Type  | Details                                                                                                                         |
| --------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------- |
| hashId                | str   | The Region's [[Glossary#HashId\|HashId]].                                                                                       |
| urid                  | int   | The Region's [[Glossary#URID\|URID]].                                                                                           |
| userModelId           | int❔  | If this Region was specified by a user (and not IMPLAN), this is the Region's user + model identifier.                          |
| description           | str   | A description of the Region.                                                                                                    |
| modelId               | int   | The Region's Model Id, unique only to this Region in a specific [[Datasets\|dataset]].                                          |
| modelBuildStatus      | str   | The current status of the Region's build progress. If this is `"Complete"`, the Region is ready for inclusion in impacts.       |
| employment            | float |                                                                                                                                 |
| output                | float |                                                                                                                                 |
| valueAdded            | float |                                                                                                                                 |
| aggregationSchemeId   | int   | The [[Aggregation Schemes\|Aggregation Scheme Id]] that this Region belongs to.                                                 |
| datasetId             | int   | The [[Datasets\|Dataset Id]] that this Region belongs to.                                                                       |
| datasetDescription    | str   | A description of the [[Datasets\|dataset]] this Region belongs to.                                                              |
| fipsCode              | int❔  | The [FIPS](https://en.wikipedia.org/wiki/Federal_Information_Processing_Standards) code for this Region, if it has one.         |
| provinceCode          | int❔  | The [Canadian Province](https://en.wikipedia.org/wiki/Provinces_and_territories_of_Canada) code for this Region, if it has one. |
| m49Code               | int❔  | The [M49](https://unstats.un.org/unsd/methodology/m49/)code for this Region, if it has one.                                     |
| regionType            | str   | This Region's [[RegionTypes]]                                                                                                    |
| hasAccessibleChildren | bool  | Whether or not there are any child Regions under this Region.                                                                   |
| regionTypeDescription | str   | A description of the [[RegionTypes]] this Region belongs to.                                                                     |
| geoId                 | str❔  | The [GeoId](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html)for this Region, if it has one.     |
| isMrioAllowed         | bool  | Is this Region allowed to be included in [[Glossary#MRIO\|MRIO]] impacts?                                                       |

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/{regionId}`

This endpoint allows a user to pull high level region information by a specific urid, within an aggregation scheme and data set.

| Parameter           | Type       | Details                                                                              |
| ------------------- | ---------- | ------------------------------------------------------------------------------------ |
| aggregationSchemeId | int        | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                      |
| datasetId           | int        | The [[Datasets\|Data Set Id]] to filter by.                    .                     |
| regionId            | str or int | The [[Glossary#HashId\|HashId]] or the [[Glossary#URID\|URID]] of the user's Region. |

---

## Example:

### `GET /api/v1/region/1/119/yDxXX13pxJ`

```json
// ❗this is only a portion of example data
{
    "hashId": "yDxXX13pxJ",
    "urid": 1012102,
    "userModelId": null,
    "description": "Oregon",
    "modelId": 4877,
    "modelBuildStatus": "Complete",
    "employment": 2482433.4324796004,
    "output": 403857143816.1361,
    "valueAdded": 232201737262.67773,
    "aggregationSchemeId": 1,
    "datasetId": 49,
    "datasetDescription": "2017",
    "fipsCode": "41",
    "provinceCode": null,
    "m49Code": null,
    "regionType": "State",
    "hasAccessibleChildren": false,
    "regionTypeDescription": "State",
    "geoId": "41",
    "isMrioAllowed": true
}
```

