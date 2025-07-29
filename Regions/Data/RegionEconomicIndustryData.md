# Economic Industry Data

This endpoint returns region specific industry data to use as a starting place for making industry customizations.

| Property             | Type  | Details                                                              |
| -------------------- | ----- | -------------------------------------------------------------------- |
| isCustomized         | bool  | Whether or not this is a [[RegionCustomization\|Customized Region]]. |
| industryEconomicData | array | A list of all the Industries and their defined Economic Data.        |

##### `industryEconomicData`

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

## `GET /api/v1/region/EconomicIndustryData/{aggregationSchemeId}`

| Parameter           | Type  | Details                                                                                          |     |
| ------------------- | ----- | ------------------------------------------------------------------------------------------------ | --- |
| aggregationSchemeId | int   | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by.                                  |     |
| hashId              | str❔ | An optional [[Glossary#Query Parameters\|Query Parameter]] to limit the data to a single Region. |     |
| urid                | int❔ | An optional Query Parameter to limit the data to a single Region.                                |     |
| userModelId         | int❔ | An optional Query Parameter to limit the data to a single Region.                                |     |

### Note: Only one of `hashId`, `urid`, _or_ `userModelId` may be specified.

### Example:

#### `GET /api/v1/region/EconomicIndustryData/1?hashId=yDxXX13pxJ`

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