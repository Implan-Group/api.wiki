# `GET /api/v1/regions/export/{aggregationSchemeId}/region-institution-industry-demand`

This endpoint provides a `csv` of institution industry demand data for a given industry as found in IMPLAN Cloud under `Regions -> Industry Accounts -> Reports -> Institution Industry Demand`.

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

### `GET /api/v1/regions/export/1/region-institution-industry-demand?hashId=9EbJv6yJb0`

```csv
# This is only a portion of example data
Code,Description,Household Demand,Federal Government Demand,State and Local Government Demand,Capital,Inventory,Domestic Exports,Foreign Exports
1,Oilseed farming,52219.0,63.0,2266.0,0,0,6025855.0,4297942.0
```