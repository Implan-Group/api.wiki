# Region Data - Multiplier Summary

Exports a Region's summary multipliers as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-multipliers-summary`

This endpoint provides a `csv` of summary multipliers of an effect type and industry as found in IMPLAN Cloud under `Regions -> Multipliers -> Summary Multipliers`.

| Parameter           | Spec  | Type  | Details                                                                        |
| ------------------- | ----- | ----- | ------------------------------------------------------------------------------ |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.                                         |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.                                       |
| urid                | query | int❔ | The `Urid` of the Region to filter by.                                         |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by.                                  |
| effectType          | query | str   | The [[Effect Type\|Region Data - Multipliers#-effect-type]] of the multipliers. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/region-multipliers-summary?hashId=Rgxp47ZPxK&effectType=Output`

#### 📥 Response

> ```csv
> Display Code,Display Description,Indirect Multiplier Sum,Type I Multiplier,Induced Multiplier,Type SAM Multiplier
> 1,Oilseed farming,0.70,2.0,0.50,3.0
> ```
