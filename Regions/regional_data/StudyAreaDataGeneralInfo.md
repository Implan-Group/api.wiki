# Study Area Data - Industry Detail

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/StudyAreaDataIndustryDetail`

This endpoint provides a `csv` of data equivalent to the tables found in IMPLAN Cloud under `Regions -> Regions Overview` and `Study Area Data -> Industry Detail`.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/regions/export/1/StudyAreaDataIndustryDetail?hashId=9EbJv6yJb0`

#### 📥 Response

> ```csv
> Region Name,Fips,Population,Land Area,Region Type,Dataset Year,Industry Aggregation Description,Commodity Aggregation Description,Industry Count,Total Personal Income,Total Households,Households 40-50k,Households 30-40k,Households 150-200k,Households GT200k,Households 15-30k,Households 70-100k,Households 100-150k,Households 50-70k,Households LT15k
> Oregon,41000,4142776,96002.5,state,2017,536 unaggregated,536 unaggregated,487,197878312247.0,1624794.0,147721.0,161483.0,72434.0,69725.0,258964.0,259537.0,211668.0,247952.0,195305.0
> ```