# Region Data - Commodity Summary

Exports a Region's Commodity summary as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-commodity-summary`

This endpoint provides a `csv` of commodity summary data as found in IMPLAN Cloud under `Regions -> Social Accounts -> Reports -> Commodity Summary -> Commodity Summary`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/region-commodity-summary?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Commodity Code,Description,Industry Commodity Production,Institutional Commodity Production,Total Commodity Supply,Local Use of Local Supply,Intermediate Commodity Demand,Institutional Commodity Demand,Total Gross Commodity Demand,Domestic S/D Ratio
> 3001,Oilseeds,11062208.0,21472389.0,32534597.0,2381103.0,230065268.0,0,230065268.0,0.0
> ```
