# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionMultipliersDetailed`

This endpoint provides a `csv` of detailed multipliers of an effect type and industry as found in IMPLAN Cloud under `Regions -> Multipliers -> Detailed Multipliers`.

| Parameter           | Spec  | Type  | Details                                                                        |
| ------------------- | ----- | ----- | ------------------------------------------------------------------------------ |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.                   |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.                    |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.                        |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by.          |
| effectType          | query | str   | The [[RegionMultipliers#Effect Type\|Effect Type]] of the multipliers. |
| industryCode        | query | int   | The [[IndustryCodes\|Industry Code]] of the industry.                          |

> [!NOTE]
> Unlike other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified, there is no default.

---

## Example

### `GET /api/v1/regions/export/1/RegionMultipliersDetailed?hashId=9EbJv6yJb0&effectType=Output&industryCode=1`

```csv
# This is only a portion of example data
Display Code,Display Description,Indirect Multiplier Sum,Type I Multiplier,Induced Multiplier,Type SAM Multiplier
1,Oilseed farming,0.001480,4.0,5.46153692049244E-07,4.0
```