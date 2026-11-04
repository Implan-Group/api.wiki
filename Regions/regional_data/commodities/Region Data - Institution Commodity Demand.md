# Region Data - Institution Commodity Demand

Exports how much of each Commodity a Region's institutions buy, such as households, government, capital, and exports, as a CSV file.

This is the whole Region's demand by institution. For one Commodity at a time, see [[Region Data - Commodity Institutional Demand]].

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/study-area-data-institution-commodity-demand`

This endpoint provides a `csv` of data equivalent to the `Regions Institution Commodity Demand` dashboard found in IMPLAN Cloud under `Regions -> Study Area Data -> Institution Commodity Demand`. It is for United States Regions; Canadian and International Regions have their own routes, below, because their government columns differ.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| hashId              | query | str  | The `HashId` of the Region to filter by. |

The columns are `Display Code`, `Display Description`, `Sum of Households`, `Sum of Federal Government`, `Sum of State and Local Government`, `Capital`, `Inventory`, `Domestic Exports`, and `Foreign Exports`.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/study-area-data-institution-commodity-demand/can`

# `GET /api/v1/regions/export/{aggregationSchemeId}/study-area-data-institution-commodity-demand/intl`

The same report for a Canadian or an International Region.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| hashId              | query | str  | The `HashId` of the Region to filter by. |

Government is a single `Government` column rather than the United States' Federal and State and Local columns: `Display Code`, `Display Description`, `Sum of Households`, `Government`, `Capital`, `Inventory`, `Domestic Exports`, and `Foreign Exports`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/study-area-data-institution-commodity-demand?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Display Code,Display Description,Sum of Households,Sum of Federal Government,Sum of State and Local Government,Capital,Inventory,Domestic Exports,Foreign Exports
> 3001,Oilseeds,0,0,0,0,0,3984322.924672799,4355495.189922291
> 3002,Grains,49891664.57313882,0,3186034.8750813054,0,0,53757957.89862722,73632087.10448617
> ```
