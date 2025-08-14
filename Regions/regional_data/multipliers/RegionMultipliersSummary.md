# `GET /api/v1/regions/export/{aggregationSchemeId}/region-multipliers-summary`

This endpoint provides a `csv` of summary multipliers of an effect type and industry as found in IMPLAN Cloud under `Regions -> Multipliers -> Summary Multipliers`.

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

### `GET /api/v1/regions/export/1/region-multipliers-summary?hashId=9EbJv6yJb0&effectType=Output`

```csv
# This is only a portion of example data
Display Code,Display Description,Indirect Multiplier Sum,Type I Multiplier,Induced Multiplier,Type SAM Multiplier
1,Oilseed farming,0.70,2.0,0.50,3.0
```