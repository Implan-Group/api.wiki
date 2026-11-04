# Region Data - Industry Output Outlay Summary

Exports a Region's Industry output and outlay summary as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-industry-output-outlay-summary`

This endpoint provides a `csv` of industry output/outlay data as found in IMPLAN Cloud under `Regions -> Industry Accounts -> Reports -> Industry Output/Outlay Summary`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!NOTE]
> This data is also available for Canadian and International Regions.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/region-industry-output-outlay-summary?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Display Code,Display Description,Total Outlay,Intermediate Outlay,Institutional Outlay,Intermediate Imports,Value Added,Total Output,Intermediate Output,Final Demand
> 1,Oilseed farming,11246990.0,3285233.0,48505.0,2662907.0,5250343.0,11246990.0,868642.0,10378347.0
> ```
