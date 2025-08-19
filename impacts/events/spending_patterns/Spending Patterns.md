# Spending Patterns

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/16580444815515-Custom-Spending-Pattern

---

## 🖽 The Spending Pattern Object

| Property                   | Type  | Details                                      |
| -------------------------- | ----- | -------------------------------------------- |
| id                         | int❔ |                                              |
| eventId                    | int❔ |                                              |
| isIntermediateExpenditure  | bool  |                                              |
| isSamValue                 | bool  |                                              |
| payingCode                 | int   |                                              |
| title                      | str   |                                              |
| spendingPatternType        | int   |                                              |
| templateType               | str   | `Spending Pattern Type`                      |
| spendingPatternCommodities | array | A list of `Spending Pattern Detail` objects. |

---

## 🖽 The Spending Pattern Detail Object

| Property                | Type  | Details                                 |
| ----------------------- | ----- | --------------------------------------- |
| coefficient             | float |                                         |
| commodityCode           | int   | The Commodity's [Code](CommodityCodes). |
| effect                  | str   | The [[Impacts#📋Impact Types]]          |
| id                      | int❔ |                                         |
| isSamValue              | bool  |                                         |
| localPurchasePercentage | float |                                         |
| commodityDescription    | str   |                                         |
| userSpendingPatternId   | int❔ |                                         |
| isNew                   | bool  |                                         |

---

## 🖽 The Spending Pattern Commodity Object

| Property                | Type    | Details                                                                                        |
| ----------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| coefficient             | float❔ |                                                                                                |
| commodityCode           | int     | The [Code](CommodityCodes).                                                                    |
| commodityDescription    | str     | A description for the Commodity.                                                               |
| localPurchasePercentage | float❔ | The percentage of this Commodity that is purchased locally (defaults to 1.0 = 100%).           |
| isSamValue              | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| isUserCoefficient       | bool    |                                                                                                |

---

## 📋Spending Pattern Types

| Code | Name        | Details |
| ---- | ----------- | ------- |
|      | Industry    |         |
|      | Institution |         |
|      | Custom      |         |
|      | Household   |         |

---

## 🌐 Endpoints

- [[Spending Pattern by Id]]