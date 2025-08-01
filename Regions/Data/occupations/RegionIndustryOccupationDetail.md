# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionIndustryOccupationDetail`

This endpoint provides a `csv` of industry occupation details as found in IMPLAN Cloud under `Regions -> Occupation Data -> Industry Occupation Detail`.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |
| body                | body  | str   | Fully formed `json` for the Export Request (see below)                |

| Property                   | Type       | Details                                                                                         |
| -------------------------- | ---------- | ----------------------------------------------------------------------------------------------- |
| occupationAggregationLevel | str        | One of `Total`, `Major`, `Minor`, `Broad`, or `Detail`.                                         |
| occupationDataYear         | int        | The [[DataYears\|Data Year]] to be used.                                                        |
| industryCode               | int        | The [[IndustryCodes\|Industry Code]] for the Industry.                                          |
| occupationCodeFilter       | array[str] | A list of [Occupation Codes](https://www.bls.gov/oes/2023/may/oes_stru.htm) used for filtering. |

## Example
```json
{
  "occupationDataYear": 2019,
  "occupationAggregationLevel": 3,
  "industryCode": 1,
  "occupationCodeFilter": ["11-1000", "37-2000", "51-1000"]
}
```


> [!NOTE]
> Unlike many other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified for any of these endpoints. Failure to specify exactly one of those values will result in an error.

> [!CAUTION]
> This data is also available for Canadian and International Regions.

## Example

### `GET /api/v1/regions/export/14/RegionIndustryOccupationDetail?hashId=9pbP1nM0VN`

```csv
# This is only a portion of example data
Display Code,Display Description,Total Outlay,Intermediate Outlay,Institutional Outlay,Intermediate Imports,Value Added,Total Output,Intermediate Output,Final Demand
1,Oilseed farming,11246990.0,3285233.0,48505.0,2662907.0,5250343.0,11246990.0,868642.0,10378347.0
```