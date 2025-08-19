# Industry Data

---

## 🖽 The Industry Data Object

| Property             | Type  | Details                                                              |
| -------------------- | ----- | -------------------------------------------------------------------- |
| isCustomized         | bool  | Whether or not this is a [[RegionCustomization\|Customized Region]]. |
| industryEconomicData | array | A list of `Industry Economic Data` objects.                          |

---

## 🖽 The Industry Economic Data Object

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
