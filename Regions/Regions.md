# Regions

Not all economic models are built by default. Sometimes you may want to create a customized region, or combine several non-overlapping regions together to emulate a single economic region.

Most Regional endpoints return a single Region or list of Regions in `json` format.

---

## 🖽 The Region Object

| Property              | Type  | Details                                                                                                                         |
| --------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------- |
| hashId                | str   | The Region's [[Glossary#HashId\|HashId]].                                                                                       |
| urid                  | int   | The Region's [[Glossary#URID\|URID]].                                                                                           |
| userModelId           | int❔ | If this Region was specified by a user (and not IMPLAN), this is the Region's user + model identifier.                          |
| description           | str   | A description of the Region.                                                                                                    |
| modelId               | int   | The Region's Model Id, unique only to this Region in a specific [[Datasets\|dataset]].                                          |
| modelBuildStatus      | str   | The current status of the Region's build progress. If this is `"Complete"`, the Region is ready for inclusion in impacts.       |
| employment            | float |                                                                                                                                 |
| output                | float |                                                                                                                                 |
| valueAdded            | float |                                                                                                                                 |
| aggregationSchemeId   | int   | The [[Aggregation Schemes\|Aggregation Scheme Id]] that this Region belongs to.                                                 |
| datasetId             | int   | The [[Datasets\|Dataset Id]] that this Region belongs to.                                                                       |
| datasetDescription    | str   | A description of the [[Datasets\|dataset]] this Region belongs to.                                                              |
| fipsCode              | int❔ | The [FIPS](https://en.wikipedia.org/wiki/Federal_Information_Processing_Standards) code for this Region, if it has one.         |
| provinceCode          | int❔ | The [Canadian Province](https://en.wikipedia.org/wiki/Provinces_and_territories_of_Canada) code for this Region, if it has one. |
| m49Code               | int❔ | The [M49](https://unstats.un.org/unsd/methodology/m49/)code for this Region, if it has one.                                     |
| regionType            | str   | This Region's [[RegionTypes]]                                                                                                   |
| hasAccessibleChildren | bool  | Whether or not there are any child Regions under this Region.                                                                   |
| regionTypeDescription | str   | A description of the [[RegionTypes]] this Region belongs to.                                                                    |
| geoId                 | str❔ | The [GeoId](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html)for this Region, if it has one.     |
| isMrioAllowed         | bool  | Is this Region allowed to be included in [[Glossary#MRIO\|MRIO]] impacts?                                                       |

---

## 📋Region Types

A Region Type defines a particular geographic area, from small local regions to entire countries.

- **Country**
	- A country, such as `The United States`, `Canada`, or `Japan`
-  **State **
	- A US State such as `Oregon` or `Wisconsin`
	- A US Territory such as `Guam` or `Puerto Rico`
	- A Canadian Province such as `Alberta` or `British Columbia`
- **County**
	- A county inside of a US State such as `Mecklenburg County, NC`
	- A Candian Economic Region.
- **Zipcode**
	- A US 5-digit zip code such as `54742`
- **MSA** -- https://en.wikipedia.org/wiki/Metropolitan_statistical_area
	- A US metropolitan statistical area such as `Eau Claire  WI MSA`
- **CD** -- https://en.wikipedia.org/wiki/Congressional_district
	- A US congressional district such as `OR-03` (Oregon's 3rd Congressional District)

---

## 📋Regional Identifiers

There are several different identifiers used to refer to a particular Region.

> [!CAUTION]
> Any endpoint that can accept a `HashId`, `Urid`, or `UserModelId` as part of a query parameter will only accept _one_ of those identifiers. Attempting to specify more than one will result in an error.

> [!WARNING]
> `Urid`,  `UserModelId`, and `ModelId` are actively being phased out in support of only `HashId`.
> Future endpoints will only support `HashId`.

### HashId

A Hash Identifier (`hashid`) is associated with a specific [[Regions|Region]], which may be a country, state, metropolitan statistical area (MSA), county, congressional district (CD), zip code, combined, or customized region. This is a way to identify a geography before economic modeling data (such as multipliers) has been created.
A HashId is a sequence of letters and numbers, such as `Bzxjpp2YbN` or `rDalqKB8bq`

> [!INFO]
> `HashId` may be referred to as `HashId`, `hashId`, or `hashid` interchangeably.

### URID

A Universal Region Identifier (`urid`) is the former way to refer to a unique [[Regions|Region]]. 
A Urid is a number, such as `1742924` and `1738375`

> [!NOTE]
> The proper term is `Urid` or `urid`, _not_ `UrId` nor `urId`.

### UserModelId

A User Model Identifier (`UserModelId`)  refers to a Region created by a user (customized and/or combined). This was the old way to refer to a non-IMPLAN region and has mostly been deprectiated.

### ModelId

A Model Identifier `(ModelId)` is an old way to refer to a regional model. It is no longer used.

---

## 🌐 Endpoints

- [[Regional Data Exports]]

- [[Build and Return Regions]]
- [[Build Batch Regions]]
- [[Get Built Regions]]
- [[Get Region by Id]]
- [[Get Region Types]]
- [[Regional Children]]
- [[Regions - Top Level]]