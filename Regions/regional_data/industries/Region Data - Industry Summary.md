# Region Data - Industry Summary

Exports a Region's Study Area Data Industry summary as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/StudyAreaDataIndustrySummary`

This endpoint provides a `csv` of data equivalent to the `Region Industries Summary` table found in IMPLAN Cloud under `Regions -> Study Area Data -> Industry Summary`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/StudyAreaDataIndustrySummary?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Industry Code,Description,Total Employment,Total Output,Total Intermediate Inputs,Total Value Added,Labor Income
> 1,Oilseed farming,18.0,11246990.0,5996646.0,5250343.0,2371463.0
> ```
