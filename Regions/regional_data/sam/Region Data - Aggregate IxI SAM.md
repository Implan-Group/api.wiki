# Region Data - Aggregate IxI SAM

Exports a Region's aggregate Industry-by-Industry SAM as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/study-area-data-aggregate-ixi-sam`

This endpoint provides a zipped CSV file containing a Region's Aggregate IxI SAM Output data as found in IMPLAN Cloud under `Regions -> Industry Accounts -> IxI Social Accounting Matrix -> Aggregate IxI SAM`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!NOTE]
> This endpoint will work for US, Canadian, and International industry sets.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/study-area-data-aggregate-ixi-sam?hashId=Bzxjpp2YbN`

#### 📥 Response

> ```csv
> PayingCode,PayingDescription,ReceivingCode,ReceivingDescription,Value
> 1001,Industry Total,1001,Industry Total,142611575662.0
> 1001,Industry Total,5001,Employee Compensation,175172490459.0
> 1001,Industry Total,6001,Proprietor Income,25362271926.0
> ```
