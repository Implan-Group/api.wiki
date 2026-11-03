# Region Data - Industry Commodity Production

Exports the Commodities that one Industry produces in a Region, as a CSV file.

This is the producing Industry's view. For the Industries and institutions that produce one Commodity, see [[Region Data - Commodity Production]].

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/region-industry-commodity-production/{industryCode}`

This endpoint provides a `csv` of data equivalent to the `Commodity Production` table found in IMPLAN Cloud under `Regions -> Social Accounts -> Balance Sheets -> Industry Balance Sheets -> Commodity Production`.

| Parameter           | Spec  | Type | Details                                                     |
| ------------------- | ----- | ---- | ----------------------------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.                      |
| industryCode        | route | int  | The Industry to report on, by its code in that scheme.      |
| hashId              | query | str  | The `HashId` of the Region to filter by.                    |

The columns are `Code`, `Description`, `Commodity Production`, `Byproduct Coefficient`, and `Regional Market Share`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/region-industry-commodity-production/1?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Code,Description,Commodity Production,Byproduct Coefficient,Regional Market Share
> 3001,Oilseeds,6456118.294453438,99.22809221027292,0.4973463100420083
> 3019,Support activities for agriculture and forestry,30474.26756782779,0.46837794698694296,1.752934555618585E-05
> ```
