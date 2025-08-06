# `GET /api/v1/regions/export/{aggregationSchemeId}/study-area-data-aggregate-ixi-sam`

This endpoint provides a zipped CSV file containing a Region's Aggregate IxI SAM Output data as found in IMPLAN Cloud under `Regions -> Industry Accounts -> IxI Social Accounting Matrix -> Aggregate IxI SAM`.

> [!CAUTION]
> This endpoint will work for US, Canadian, and International industry sets.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

> [!NOTE]
> Unlike other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified, there is no default.

---

## Example

### `GET /api/v1/regions/export/14/study-area-data-aggregate-ixi-sam?hashId=Bzxjpp2YbN`

```csv
# This is only a portion of example data
PayingCode,PayingDescription,ReceivingCode,ReceivingDescription,Value
1001,Industry Total,1001,Industry Total,142611575662.0
1001,Industry Total,5001,Employee Compensation,175172490459.0
1001,Industry Total,6001,Proprietor Income,25362271926.0
```