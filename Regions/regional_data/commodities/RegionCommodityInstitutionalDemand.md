# Region Commodities - Institutional Demand

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-commodity-institutional-demand/{commodityCode}`

This endpoint provides a `csv` of institutional demand data for a given commodity as found in IMPLAN Cloud under `Regions -> Social Accounts -> Balance Sheets -> Commodity Balance Sheets -> Institutional Demand`.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| commodityCode       | route | int   | The [[CommodityCodes\|Commodity Code]] to filter by.                  |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/regions/export/1/region-commodity-institutional-demand/3019?hashId=9EbJv6yJb0`

#### 📥 Response

> ```csv
> Code,Description,RPC,Gross Demand,Regional Demand
> 10001,Households LT15k,0.0,561671.0,542240.0
> ```