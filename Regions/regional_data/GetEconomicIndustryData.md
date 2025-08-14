# Get Economic Industry Data

---

# `GET /api/v1/region/EconomicIndustryData/{aggregationSchemeId}`

This endpoint returns region specific industry data to use as a starting place for making industry customizations.

| Parameter           | Spec  | Type  | Details                                                                                          |
| ------------------- | ----- | ----- | ------------------------------------------------------------------------------------------------ |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                                  |
| hashId              | query | str❔ | An optional [[Glossary#HashId\|HashId]] for the Region the customized industry will belong to.             |
| urid                | query | int❔ | An optional [[Glossary#URID\|urid]] for the Region the customized industry will belong to.                 |
| userModelId         | query | int❔ | An optional [[Glossary#UserModelId\|User Model Id]] for the Region the customized industry will belong to. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/region/EconomicIndustryData/1?hashId=yDxXX13pxJ`

#### 📤 Request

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
>         },
>     ]
> }
> ```

