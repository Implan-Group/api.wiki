# Region - Study Area Detail - IxC SAM

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/StudyAreaDataDetailIxCSam`

This endpoint provides a zipped CSV file containing a Region's IxC SAM Output data as found in IMPLAN Cloud under `Regions -> Social Accounts -> IxC Social Accounting Matrix -> Export Detail IxC SAM`.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

> [!NOTE]
> This endpoint will work for US, Canadian, and International industry sets.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/regions/export/14/StudyAreaDataDetailIxCSam?hashId=Bzxjpp2YbN`

#### 📥 Response

> ```csv
> PayingCode, PayingDescription, ReceivingCode, ReceivingDescription, TransferCode, TransferDescription, Value
> 1,Oilseed farming,3001,Oilseeds,15050,Commodity Use,26897.0
> 1,Oilseed farming,3010,All other crops,15050,Commodity Use,14609.0
> 1,Oilseed farming,3011,Beef cattle,15050,Commodity Use,2407.0
> ```