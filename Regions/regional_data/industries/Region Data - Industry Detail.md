# Region Data - Industry Detail

Exports a Region's Study Area Data Industry detail as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/StudyAreaDataIndustryDetail`

This endpoint provides a `csv` of data equivalent to the `Region Industries Detail` table found in IMPLAN Cloud under `Regions -> Study Area Data -> Industry Detail`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

> [!NOTE]
> **CANADA**: Use `/api/v1/regions/export/can/{aggregationSchemeId}/StudyAreaDataIndustryDetail`.<br>
> **INTL**: Use `/api/v1/regions/export/intl/{aggregationSchemeId}/StudyAreaDataIndustryDetail`.
>
> This route also answers for a Canadian or International Region, but with the United States columns, such as `Proprietor Income`. The Canadian and International routes return that geography's own columns, such as `Gross Mixed Income` and `Gross Operating Surplus`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/StudyAreaDataIndustryDetail?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Industry Code,Description,Total Output,Wage and Salary Employment,Employee Compensation,Proprietor Employment,Proprietor Income,Other Property Income,Taxes on Production and Imports Net of Subsidies
> 1,Oilseed farming,11246990.0,2.0,67672.0,16.0,2303791.0,3148290.0,-269410.0
> `> ``
