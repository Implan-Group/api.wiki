# Industry Data

The objects that [[Get Economic Industry Data]] returns and [[Customize Industry]] accepts.

---

## 🖽 The Industry Data Object

| Property             | Type  | Details                                     |
| -------------------- | ----- | ------------------------------------------- |
| isCustomized         | bool  | Whether or not this is a Customized Region. |
| industryEconomicData | array[Industry Economic Data] | A list of `Industry Economic Data` objects. |

---

## 🖽 The Industry Economic Data Object

| Property                  | Type  | Details |
| ------------------------- | ----- | ------- |
| industryId                | int   | The IMPLAN industry identifier. |
| industryDescription       | str   | The industry's display code and description (for example, "1 - Oilseed farming"). |
| output                    | float | The industry's total output (production), in dollars. |
| employment                | float | The industry's employment (jobs). |
| employeeCompensation      | float | The industry's employee compensation (wages, salaries, and benefits), in dollars. |
| proprietorIncome          | float | The industry's proprietor income, in dollars. |
| otherPropertyTypeIncome   | float | The industry's other property type income, in dollars. |
| taxOnProductionAndImports | float | The industry's taxes on production and imports, net of subsidies, in dollars. |
