🚧

---

## `Region` Model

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
| regionType            | str   | This Region's [[RegionType]]                                                                                                    |
| hasAccessibleChildren | bool  | Whether or not there are any child Regions under this Region.                                                                   |
| regionTypeDescription | str   | A description of the [[RegionType]] this Region belongs to.                                                                     |
| geoId                 | str❔  | The [GeoId](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html)for this Region, if it has one.     |
| isMrioAllowed         | bool  | Is this Region allowed to be included in [[Glossary#MRIO\|MRIO]] impacts?                                                       |
