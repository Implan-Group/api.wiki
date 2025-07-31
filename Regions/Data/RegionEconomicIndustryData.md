# Economic Industry Data

This endpoint returns region specific industry data to use as a starting place for making industry customizations.

| Property             | Type  | Details                                                              |
| -------------------- | ----- | -------------------------------------------------------------------- |
| isCustomized         | bool  | Whether or not this is a [[RegionCustomization\|Customized Region]]. |
| industryEconomicData | array | A list of all the Industries and their defined Economic Data.        |

## `industryEconomicData`

| Property                  | Type  | Details |
| ------------------------- | ----- | ------- |
| industryId                | int   |         |
| industryDescription       | str   |         |
| output                    | float |         |
| employment                | float |         |
| employeeCompensation      | float |         |
| proprietorIncome          | float |         |
| otherPropertyTypeIncome   | float |         |
| taxOnProductionAndImports | float |         |

---

# `GET /api/v1/region/EconomicIndustryData/{aggregationSchemeId}`

| Parameter           | Spec  | Type  | Details                                                                                          |
| ------------------- | ----- | ----- | ------------------------------------------------------------------------------------------------ |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                                  |
| hashId              | query | str❔ | An optional [[Glossary#HashId\|HashId]] for the Region the customized industry will belong to.             |
| urid                | query | int❔ | An optional [[Glossary#URID\|urid]] for the Region the customized industry will belong to.                 |
| userModelId         | query | int❔ | An optional [[Glossary#UserModelId\|User Model Id]] for the Region the customized industry will belong to. |

## Example:

### `GET /api/v1/region/EconomicIndustryData/1?hashId=yDxXX13pxJ`

```json
// ❗this is only a portion of example data
{
    "isCustomized": false,
    "industryEconomicData": [
        {
            "industryId": 1855,
            "industryDescription": "1 - Oilseed farming",
            "output": 5623495.13867538,
            "employment": 9.39199670346885,
            "employeeCompensation": 33836.0984287552,
            "proprietorIncome": 1151895.53373233,
            "otherPropertyTypeIncome": 1574145.22426301,
            "taxOnProductionAndImports": -134705.135564757
        },
    ]
}
```

---

# `POST /api/v1/region/build/CustomizeIndustry/{aggregationSchemeId}`

This endpoint initiates a new model build that incorporates user provided industry customizations. Only the industries being customized need to be provided in the request body customization array. All fields must be provided for each customization.

| Parameter           | Spec  | Type | Details                                                         |
| ------------------- | ----- | ---- | --------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by. |

| Property               | Type  | Details                                                                                                    |
| ---------------------- | ----- | ---------------------------------------------------------------------------------------------------------- |
| modelName              | str   | The name/description for the customized industry.                                                          |
| hashId                 | str❔ | An optional [[Glossary#HashId\|HashId]] for the Region the customized industry will belong to.             |
| urid                   | int❔ | An optional [[Glossary#URID\|urid]] for the Region the customized industry will belong to.                 |
| userModelId            | int❔ | An optional [[Glossary#UserModelId\|User Model Id]] for the Region the customized industry will belong to. |
| customizedIndustryData | array | An array of the `industry economic data.                                                                   |

## Example:

### `POST /api/v1/region/build/CustomizeIndustry/1`

```json
// ❗this is only a portion of example data
{    
    "modelName": "Customized Model Name",
    "urid": 2177236,
    "userModelId": null,
    "hashId": null,
    "customizedIndustryData": [
        {
            "output": 880065020.8526169,
            "employeeCompensation": 1290736.0910256733,
            "proprietorIncome": 242123266.86085218,
            "otherPropertyTypeIncome": 190558603.13303137,
            "taxOnProductionAndImports": 1927449.7258658477,
            "employment": 900,
            "industryId": 4638
        }
    ]
}
```
