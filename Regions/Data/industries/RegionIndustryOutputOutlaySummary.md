# `GET /api/v1/regions/export/{aggregationSchemeId}/region-industry-output-outlay-summary`

This endpoint provides a `csv` of industry output/outlay data as found in IMPLAN Cloud under `Regions -> Industry Accounts -> Reports -> Industry Output/Outlay Summary`.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

> [!NOTE]
> Unlike many other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified for any of these endpoints. Failure to specify exactly one of those values will result in an error.

> [!CAUTION]
> This data is also available for Canadian and International Regions.

---

## Example

### `GET /api/v1/regions/export/1/region-industry-output-outlay-summary?hashId=9EbJv6yJb0`

```csv
# This is only a portion of example data
Display Code,Display Description,Total Outlay,Intermediate Outlay,Institutional Outlay,Intermediate Imports,Value Added,Total Output,Intermediate Output,Final Demand
1,Oilseed farming,11246990.0,3285233.0,48505.0,2662907.0,5250343.0,11246990.0,868642.0,10378347.0
```