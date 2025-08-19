# Regional Data - General Algebraic Modeling System (GAMS)

These endpoints provide the [GAMS](https://www.gams.com/) data for a particular Region.

> [!NOTE]
> All GAMS data is also available for Canadian and International Regions.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionGeneralAlgebraicModeling`

This endpoint provides a zip file containing several GAMS `.dat` files for use with GAMS systems.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[Aggregation Schemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-general-algebraic-modeling-single-file`

This endpoint provides a single `.gms` file for use with GAMS systems.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[Aggregation Schemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/regions/export/14/region-general-algebraic-modeling-single-file?hashId=9pbP1nM0VN`

#### 📥 Response

> ```gms
> 1.3001.25001	1992071.2058610576
> 1.3001.28001	2019773.1524813138
> 1.3019.25001	69.99222399402058
> ```