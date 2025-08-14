# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionMultipliersPerMillionEffects`

This endpoint provides a `csv` of detailed multipliers of an effect type and industry as found in IMPLAN Cloud under `Regions -> Multipliers -> Per Million Effects`.

| Parameter           | Spec  | Type  | Details                                                                        |
| ------------------- | ----- | ----- | ------------------------------------------------------------------------------ |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.                   |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.                    |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.                        |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by.          |
| effectType          | query | str   | The [[RegionMultipliers#Effect Type\|Effect Type]] of the multipliers. |

> [!NOTE]
> Unlike other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified, there is no default.

---

## Example

### `GET /api/v1/regions/export/1/RegionMultipliersPerMillionEffects?hashId=9EbJv6yJb0&effectType=Output`

```csv
# This is only a portion of example data
Display Code,Display Description,Direct Effects,Indirect Effects,Induced Effects,Type I Effects,Type SAM Effects
1,Oilseed farming,2000000,747669.0,575744.0,2747669.0,3323413.0
```