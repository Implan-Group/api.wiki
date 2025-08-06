# `GET /api/v1/regions/export/{aggregationSchemeId}/StudyAreaDataDetailIxISam`

This endpoint provides a zipped CSV file containing a Region's IxI SAM Output data as found in IMPLAN Cloud under `Regions -> Industry Accounts -> IxI Social Accounting Matrix -> Export Detail IxI SAM`.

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

### `GET /api/v1/regions/export/14/StudyAreaDataDetailIxISam?hashId=Bzxjpp2YbN`

```csv
# This is only a portion of example data
PayingCode, PayingDescription, ReceivingCode, ReceivingDescription, TransferCode, TransferDescription, Value
1,Oilseed farming,1,Oilseed farming,15055,Industry Use,10900.0
1,Oilseed farming,2,Grain farming,15055,Industry Use,407.0
1,Oilseed farming,3,Vegetable and melon farming,15055,Industry Use,855.0
```