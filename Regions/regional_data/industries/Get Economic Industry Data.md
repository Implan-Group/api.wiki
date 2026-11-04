# Get Economic Industry Data

Returns a Region's economic data for each Industry.

---

# `GET /api/v1/region/EconomicIndustryData/{aggregationSchemeId}`

This endpoint returns region specific industry data to use as a starting place for making industry customizations.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/region/EconomicIndustryData/14?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```json
> {
>     "isCustomized": false,
>     "industryEconomicData": [
>         {
>             "industryId": 1855,
>             "industryDescription": "1 - Oilseed farming",
>             "output": 5623495.13867538,
>             "employment": 9.39199670346885,
>             "employeeCompensation": 33836.0984287552,
>             "proprietorIncome": 1151895.53373233,
>             "otherPropertyTypeIncome": 1574145.22426301,
>             "taxOnProductionAndImports": -134705.135564757
>         }
>     ]
> }
> ```
