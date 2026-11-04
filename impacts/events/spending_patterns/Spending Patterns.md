# Spending Patterns

A Spending Pattern is the set of Commodities, and their proportions, that an [[Event|Events]] spends on.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/16580444815515-Custom-Spending-Pattern

---

## 🖽 The Spending Pattern Object

| Property                   | Type  | Details                                      |
| -------------------------- | ----- | -------------------------------------------- |
| id                         | int❔ | The Spending Pattern's identifier; `null` for an unsaved template Spending Pattern. |
| eventId                    | int❔ | The identifier of the event this Spending Pattern belongs to; `null` for a template. |
| isIntermediateExpenditure  | bool  | Whether the Spending Pattern represents intermediate expenditures. |
| isSamValue                 | bool  | Whether the values are sourced from the Social Accounting Matrix (SAM). |
| payingCode                 | int   | The specification code of the paying industry or institution the Spending Pattern describes. |
| title                      | str   | The Spending Pattern's title; empty for an unsaved template. |
| spendingPatternType        | int   | The numeric Spending Pattern type identifier. |
| templateType               | str   | `Spending Pattern Type`                      |
| spendingPatternCommodities | array[Spending Pattern Detail] | A list of `Spending Pattern Detail` objects. |

---

## 🖽 The Spending Pattern Detail Object

| Property                | Type  | Details                        |
| ----------------------- | ----- | ------------------------------ |
| coefficient             | float | The commodity's share (coefficient) of the spending, between 0 and 1. |
| commodityCode           | int   | The Commodity's Code.          |
| effect                  | str   | The [[Impact Type\|Impacts#-impact-types]] |
| id                      | int❔  | The detail row's identifier; `null` for an unsaved template Spending Pattern. |
| isSamValue              | bool  | Whether the coefficient is sourced from the Social Accounting Matrix (SAM). |
| localPurchasePercentage | float | The local purchase percentage applied to this commodity, between 0 and 1. |
| commodityDescription    | str   | The commodity's name. |
| userSpendingPatternId   | int❔  | The identifier of the user Spending Pattern this detail belongs to; `null` for a template. |
| isNew                   | bool  | Whether this is a newly added detail row not yet persisted. |

---

## 🖽 The Spending Pattern Commodity Object

| Property                | Type    | Details                                                                                        |
| ----------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| coefficient             | float❔ | The share of the spending pattern allocated to this commodity (the production-function coefficient). |
| commodityCode           | int     | The Commodity's code, such as `3001` for Oilseeds.                                             |
| commodityDescription    | str     | A description for the Commodity.                                                               |
| localPurchasePercentage | float❔ | The percentage of this Commodity that is purchased locally (defaults to 1.0 = 100%).           |
| isSamValue              | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| isUserCoefficient       | bool    | Whether `coefficient` was supplied by the caller rather than taken from the dataset default. |

---

## 📋 Spending Pattern Types

| Code | Name        | Details |
| ---- | ----------- | ------- |
|      | Industry    | The spending pattern of an Industry, by Industry code. |
|      | Institution | The spending pattern of an institution. |
|      | Custom      | A spending pattern you define. |
|      | Household   | The spending pattern of a household income group. |

---

## 🌐 Endpoints

- [[Spending Pattern by Id]]
