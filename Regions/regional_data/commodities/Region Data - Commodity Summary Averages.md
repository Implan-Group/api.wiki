# Region Data - Commodity Summary Averages

Exports a Region's Commodity summary averages as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-commodity-summary-averages`

This endpoint provides a `csv` of commodity summary data as found in IMPLAN Cloud under `Regions -> Social Accounts -> Reports -> Commodity Summary -> Commodity Summary Averages`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/region-commodity-summary-averages?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Commodity Code,Description,Average RPC,Average RSC
> 3001,Oilseeds,0.01,0.07
> ```
