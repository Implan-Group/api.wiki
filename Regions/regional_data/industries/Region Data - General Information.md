# Region Data - General Information

Exports a Region's general information, such as its population, land area, Industry count, and households by income group, as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/StudyAreaDataGeneralInformation`

This endpoint provides a `csv` with one row of general information about the Region, equivalent to the figures shown in IMPLAN Cloud under `Regions -> Regions Overview` and `Regions -> Study Area Data -> Area Demographics`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

The columns are `Region Name`, `Fips`, `Population`, `Land Area`, `Region Type`, `Dataset Year`, `Industry Aggregation Description`, `Commodity Aggregation Description`, `Industry Count`, `Total Personal Income`, `Total Households`, and a household count for each income group, from `Households LT15k` to `Households GT200k`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/StudyAreaDataGeneralInformation?hashId=RgxpAElJaK`

#### 📥 Response

> ```csv
> Region Name,Fips,Population,Land Area,Region Type,Dataset Year,Industry Aggregation Description,Commodity Aggregation Description,Industry Count,Total Personal Income,Total Households,Households LT15k,Households 15-30k,Households 30-40k,Households 40-50k,Households 50-70k,Households 70-100k,Households 100-150k,Households 150-200k,Households GT200k
> Oregon,41000,4272371,96002.5,state,2024,528 unaggregated,528 unaggregated,486,295182682038.3359,1760416.8879579098,137058.998234643,166664.274988213,117543.888171349,123303.894152796,251210.16813762,261861.410074475,324906.550446608,169214.25167479,208653.452077416
> ```
