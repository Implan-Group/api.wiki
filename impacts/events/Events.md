# Events

Events describe the economic activity a [[Project|Projects]] analyzes. Each Event has a [[Type|Event Types]], and the object it takes depends on that type.

#### 🔗 Links
- [[Event Types]]
- https://support.implan.com/hc/en-us/articles/115009668408-Event
- https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types

---

## 🖽 The base Event Object

| Property        | Type    | Details                                    |
| --------------- | ------- | ------------------------------------------ |
| id              | guid    | The Event's unique Identifier.             |
| projectId       | guid    | The Event's Project's Identifier.          |
| impactEventType | str     | The Event's [[Type|Event Types]].            |
| title           | str     | The name of the Event.                     |
| tags            | array[str]❔ | A list of tags associated with this Event. |

> [!NOTE]
> All Event Objects have these properties in common.

---

## 🖽 The Industry Output Event Object

- [Industry Output Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0SW074GME943S0NNC9)

| Property             | Type    | Details                                              |
| -------------------- | ------- | ---------------------------------------------------- |
| output               | float❔ | The change in the Industry's Output (the total value of production/sales), in the group's dollar year. |
| employment           | float❔ | The change in the Industry's Employment (annual-average jobs, including full-time, part-time, and seasonal). |
| employeeCompensation | float❔ | The change in the Industry's Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| proprietorIncome     | float❔ | The change in the Industry's Proprietor Income (income of self-employed workers). |
| industryCode         | int     | The `Industry Code` for the Industry being effected. |
| marginType           | str❔   | One of `ProducerPrice` or `PurchaserPrice`. Only retail and wholesale industries can be margined; `PurchaserPrice` on any other industry is reverted to `ProducerPrice` before the impact runs. |
| percentage           | float❔ | The local purchase / margin percentage to apply, from 0 to 1. |
| datasetId            | int❔   | The Dataset used to resolve margins when a purchaser-price value is supplied. |

---

## 🖽 The Industry Employment Event Object

- [Industry Employment Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0STJ9XDAHKKEXCHKXM)

| Property             | Type    | Details                                              |
| -------------------- | ------- | ---------------------------------------------------- |
| output               | float❔ | The change in the Industry's Output (the total value of production/sales), in the group's dollar year. |
| employment           | float❔ | The change in the Industry's Employment (annual-average jobs, including full-time, part-time, and seasonal). |
| employeeCompensation | float❔ | The change in the Industry's Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| proprietorIncome     | float❔ | The change in the Industry's Proprietor Income (income of self-employed workers). |
| industryCode         | int     | The `Industry Code` for the Industry being effected. |

---

## 🖽 The Industry Employee Compensation Event Object

- [Industry Employee Compensation Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0SVY6EB1NB8JDG2M9J)

| Property             | Type    | Details                                              |
| -------------------- | ------- | ---------------------------------------------------- |
| output               | float❔ | The change in the Industry's Output (the total value of production/sales), in the group's dollar year. |
| employment           | float❔ | The change in the Industry's Employment (annual-average jobs, including full-time, part-time, and seasonal). |
| employeeCompensation | float❔ | The change in the Industry's Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| proprietorIncome     | float❔ | The change in the Industry's Proprietor Income (income of self-employed workers). |
| industryCode         | int     | The `Industry Code` for the Industry being effected. |

---

## 🖽 The Industry Proprietor Income Event Object

- [Industry Proprietor Income Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0S88YQ2159Y57KW14H)

| Property             | Type    | Details                                              |
| -------------------- | ------- | ---------------------------------------------------- |
| output               | float❔ | The change in the Industry's Output (the total value of production/sales), in the group's dollar year. |
| employment           | float❔ | The change in the Industry's Employment (annual-average jobs, including full-time, part-time, and seasonal). |
| employeeCompensation | float❔ | The change in the Industry's Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| proprietorIncome     | float❔ | The change in the Industry's Proprietor Income (income of self-employed workers). |
| industryCode         | int     | The `Industry Code` for the Industry being effected. |

---

## 🖽 The Labor Income Event Object

- [Labor Income Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK4RBM21EPRFG3FT96)
- https://support.implan.com/hc/en-us/articles/360052212333-Labor-Income-Events

| Property        | Type    | Details     |
| --------------- | ------- | ----------- |
| value           | float❔ | The total value of the new labor income to analyze, in the group's dollar year. |
| laborIncomeCode | int     | (see below) |

#### 📋 Labor Income Codes

| Code | Description           | Notes                            |
| ---- | --------------------- | -------------------------------- |
| 5001 | Employee Compensation | Available for US, Can, and INTL. |
| 6001 | Proprietor Income     | Available for US and Can ONLY.   |

---

## 🖽 The Industry Contribution Analysis Event Object

- [Industry Contribution Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#01JGPHV7BGJDZ1HDN8RN13TQGS)

| Property           | Type    | Details |
| ------------------ | ------- | ------- |
| output             | float❔ | The amount of existing Industry production to analyze: an absolute Output value, in the Group's Dollar Year, when `isOutputPercentage` is `false`, or a fraction of the Industry's existing production when it is `true`. |
| industryCode       | int     | The Industry code whose contribution is being measured. |
| isOutputPercentage | bool    | When `true`, `output` is a fraction (0 to 1) of the Industry's existing production; when `false`, it is an absolute dollar value. |

---

## 🖽 The Household Income Event Object

- [[Household Income Codes]]
- [Household Income Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK5313JE3N2SDN3MFY)
- https://support.implan.com/hc/en-us/articles/360052212413-Household-Income-Events

| Property            | Type    | Details                      |
| ------------------- | ------- | ---------------------------- |
| value               | float❔ | The total new household income for the specified income group to analyze, in the group's dollar year. |
| householdIncomeCode | int     | The `Household Income Code`. |

---

## 🖽 The Commodity Output Event Object

- [Commodity Ouput Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJKRPD3CR09TRQX5VBV)
- https://support.implan.com/hc/en-us/articles/360052212133-Commodity-Events

| Property                | Type       | Details                                                                                                                       |
| ----------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| output                  | float❔    | The commodity output (event value) to apply. |
| commodityCode           | int        | The `Commodity` being affected.                                                                                               |
| localPurchasePercentage | float❔    | The percentage of this commodity that is purchased locally (defaults to 1.0 = 100%)                                           |
| isSam                   | bool       | If a Local Purchase Percentage is specified, this must be `false`. Set to `true` to use the purchase percentage from the SAM. |
| datasetId               | int❔      | The Dataset used to resolve margins, when a margin array is supplied. |
| marginType              | str❔      | One of `ProducerPrice` or `PurchaserPrice`. Only commodities sold through retail and wholesale can be margined; `PurchaserPrice` on any other commodity is reverted to `ProducerPrice` before the impact runs. |
| commodities             | array[str] | A list of commodities (see below) being affected.                                                                             |

#### 🖽 The Commodity Object

| Property                | Type    | Details                                                                                        |
| ----------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| commodityCode           | int     | The Code of the Commodity.                                                                     |
| description             | str     | A description for the commodity.                                                               |
| localPurchasePercentage | float❔ | The percentage of this commodity that is purchased locally (defaults to 1.0 = 100%).           |
| isSam                   | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| margin                  | float   | The margin amount applied for this sector. |

---

## 🖽 The Industry Spending Pattern Event Object

- [Industry Spending Pattern Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJKC3E506DB7T2V8E26)
- https://support.implan.com/hc/en-us/articles/360044770854-Industry-Spending-Pattern-Event

| Property                   | Type    | Details                                                                                        |
| -------------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| output                     | float❔ | The event value, interpreted per `spendingPatternValueType` as either Intermediate Inputs (the default) or Total Output, in the group's dollar year. |
| industryCode               | int     | The `Industry Code` for the affected Industry.                                                 |
| localPurchasePercentage    | float❔ | The percentage of this Industry that is purchased locally (defaults to 1.0 = 100%).            |
| isSam                      | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| spendingPatternDatasetId   | int❔   | The Dataset that provides the spending pattern. Defaults to the user's dataset when omitted. |
| spendingPatternRegionUrid  | int❔   | The URID of the Region whose spending pattern to use. Required in a Canadian or International project, and refused in a United States one. |
| spendingPatternValueType   | str     | One of `IntermediateExpenditure` or `Output`.                                                  |
| spendingPatternCommodities | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects.                                                |

---

## 🖽 The Institutional Spending Pattern Event Object

- [Institutional Spending Pattern Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK8AHYA12S8KEGEHSW)
- https://support.implan.com/hc/en-us/articles/360052214053-Institutional-Spending-Pattern-Events

| Property                   | Type    | Details                                                                                        |
| -------------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| value                      | float❔ | The total institutional spending on goods, services, and labor to analyze, in the group's dollar year. |
| institutionCode            | int     | The `Institution Code` for the Institution being affected.                                     |
| localPurchasePercentage    | float❔ | The percentage of this Institution that is purchased locally (defaults to 1.0 = 100%).         |
| isSam                      | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| spendingPatternDatasetId   | int❔   | The Dataset that provides the spending pattern. Defaults to the user's dataset when omitted. |
| isSpendingPatternEdited    | bool    | Indicates whether this is a custom (edited) Spending Pattern or a default one.                 |
| spendingPatternRegionUrid  | int❔   | The URID of the Region whose spending pattern to use. Required when `institutionCode` is a household code. |
| spendingPatternCommodities | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects.                                                |

---

## 🖽 The Industry Impact Analysis Event Object

- [Industry Impact Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJJZ6JGTW5HJS3AEV4H)
- https://support.implan.com/hc/en-us/articles/4414451454491-Industry-Impact-Analysis-Detailed-Events

| Property                    | Type    | Details                                             |
| --------------------------- | ------- | --------------------------------------------------- |
| industryCode                | int     | The `Industry Code` of the Industry being affected. |
| intermediateInputs          | float❔ | Intermediate Inputs - the Industry's purchases of goods and services from other industries (the spending-pattern total). |
| totalEmployment             | float❔ | Total Employment (annual-average jobs, including full-time, part-time, and seasonal). |
| employeeCompensation        | float❔ | Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| proprietorIncome            | float❔ | Proprietor Income (income of self-employed workers). |
| wageAndSalaryEmployment     | float❔ | Wage-and-salary Employment (the portion of employment that is not proprietors). |
| proprietorEmployment        | float❔ | Proprietor (self-employed) Employment. |
| totalLaborIncome            | float❔ | Total Labor Income (Employee Compensation + Proprietor Income). |
| otherPropertyIncome         | float❔ | Other Property Income - gross operating surplus less proprietor income (profits, rents, interest, etc.). |
| taxOnProductionAndImports   | float❔ | Taxes on Production and Imports, net of subsidies (sales, excise, and property taxes). |
| localPurchasePercentage     | float❔ | The share of intermediate inputs purchased locally, from 0 to 1 (defaults to 1 = 100%). |
| totalOutput                 | float❔ | Total Output (Intermediate Inputs + Total Value Added). |
| isSam                       | bool    | Whether the local purchase percentage is a SAM (Social Accounting Matrix) value. |
| spendingPatternDatasetId    | int❔   | The Dataset that provides the intermediate-input spending pattern. Defaults to the user's dataset when omitted. |
| spendingPatternRegionUrid   | int❔   | The URID of the Region whose spending pattern to use. Leave it out in a United States project. A Canadian or International project refuses to run until it is set. |
| spendingPatternValueType    | str     | One of `IntermediateExpenditure` or `Output`.       |
| isLocalEmployeeCompensation | bool    | Whether the supplied Employee Compensation is a local value. |
| isFteEmployment             | bool    | Whether `totalEmployment` is expressed as full-time equivalents (FTE). Setting this (or `isWageAndSalary`) requires FTE/Wage-and-Salary conversion data to exist for the Industry Set, otherwise the request fails validation. |
| isWageAndSalary             | bool    | Whether the employment figure counts wage-and-salary jobs only. See `isFteEmployment` for the conversion-data requirement. |
| spendingPatternCommodities  | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects.     |

---

## 🖽 The Custom Industry Impact Analysis Event Object

- [Custom Industry Impact Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJJZ6JGTW5HJS3AEV4H)
- https://support.implan.com/hc/en-us/articles/26599460211739-Industry-Impact-Analysis-Custom-Events

| Property                    | Type    | Details                                         |
| --------------------------- | ------- | ----------------------------------------------- |
| specificationCode           | int     | The custom industry specification code the event applies to. |
| intermediateInputs          | float❔ | Intermediate Inputs - purchases of goods and services from other industries (the spending-pattern total). |
| totalEmployment             | float❔ | Total Employment (annual-average jobs, including full-time, part-time, and seasonal). |
| employeeCompensation        | float❔ | Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| proprietorIncome            | float❔ | Proprietor Income (income of self-employed workers). |
| wageAndSalaryEmployment     | float❔ | Wage-and-salary Employment (the portion of employment that is not proprietors). |
| proprietorEmployment        | float❔ | Proprietor (self-employed) Employment. |
| totalLaborIncome            | float❔ | Total Labor Income (Employee Compensation + Proprietor Income). |
| otherPropertyIncome         | float❔ | Other Property Income - gross operating surplus less proprietor income (profits, rents, interest, etc.). |
| taxOnProductionAndImports   | float❔ | Taxes on Production and Imports, net of subsidies (sales, excise, and property taxes). |
| localPurchasePercentage     | float❔ | The share of intermediate inputs purchased locally, from 0 to 1 (defaults to 1 = 100%). |
| totalOutput                 | float❔ | Total Output (Intermediate Inputs + Total Value Added). |
| isSam                       | bool    | Whether the local purchase percentage is a SAM (Social Accounting Matrix) value. |
| spendingPatternDatasetId    | int❔   | The Dataset that provides the intermediate-input spending pattern. Defaults to the user's dataset when omitted. |
| spendingPatternValueType    | str     | One of `IntermediateExpenditure` or `Output`.   |
| isLocalEmployeeCompensation | bool    | Whether the supplied Employee Compensation is a local value. |
| isFteEmployment             | bool    | Whether `totalEmployment` is expressed as full-time equivalents (FTE). Setting this (or `isWageAndSalary`) requires FTE/Wage-and-Salary conversion data to exist for the Industry Set, otherwise the request fails validation. |
| isWageAndSalary             | bool    | Whether the employment figure counts wage-and-salary jobs only. See `isFteEmployment` for the conversion-data requirement. |
| spendingPatternCommodities  | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects. |

---

## 🖽 The Custom Spending Pattern Event Object

- [Custom Spending Pattern Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJKHARPDE8415T4P4CY)
- https://support.implan.com/hc/en-us/articles/16580444815515-Custom-Spending-Pattern

| Property                   | Type    | Details                                         |
| -------------------------- | ------- | ----------------------------------------------- |
| value                      | float❔ | The event value, interpreted per `spendingPatternValueType` as Intermediate Inputs (default) or Total Output, in the group's dollar year. |
| specificationCode          | int     | The custom spending-pattern specification code. |
| isSpendingPatternEdited    | bool    | Whether the spending pattern has been edited from its default. |
| spendingPatternRegionUrid  | int❔   | The URID of the Region whose spending pattern to use, when sourcing the pattern from another Region. |
| spendingPatternDatasetId   | int❔   | The Dataset that provides the spending pattern. Defaults to the user's dataset when omitted. |
| spendingPatternValueType   | str     | One of `IntermediateExpenditure` or `Output`.   |
| spendingPatternCommodities | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects. |

---

## 🖽 The International Industry Impact Analysis Event Object

- https://support.implan.com/hc/en-us/articles/18728632236571-IMPLAN-International-Data

| Property                       | Type    | Details                                             |
| ------------------------------ | ------- | --------------------------------------------------- |
| industryCode                   | int     | The `Industry Code` of the Industry being affected. |
| wageAndSalaryEmployment        | float❔ | Wage-and-salary Employment (the portion of employment that is not proprietors). |
| employeeCompensation           | float❔ | Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| totalOutput                    | float❔ | Total Output (Intermediate Inputs + Total Value Added). |
| intermediateInputs             | float❔ | Intermediate Inputs - purchases of goods and services from other industries (the spending-pattern total). |
| grossOperatingSurplus          | float❔ | The Industry's gross operating surplus. |
| otherTaxOnProductionAndImports | float❔ | Other Taxes on Production and Imports, net of subsidies. |
| isSpendingPatternEdited        | bool    | Whether the spending pattern has been edited from its default. |
| spendingPatternRegionUrid      | int❔   | The URID of the Region whose spending pattern to use. The project refuses to run until it is set. |
| isSam                          | bool    | Accepted but ignored for international analyses - the local purchase percentage is never treated as a SAM value here. |
| spendingPatternDatasetId       | int❔   | The Dataset that provides the intermediate-input spending pattern. Defaults to the user's dataset when omitted. |
| spendingPatternValueType       | str     | One of `IntermediateExpenditure` or `Output`.       |
| isLocalEmployeeCompensation    | bool    | Whether the supplied Employee Compensation is a local value. |
| spendingPatternCommodities     | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects.     |

---

## 🖽 The Custom International Industry Impact Analysis Event Object

- https://support.implan.com/hc/en-us/articles/18728632236571-IMPLAN-International-Data

| Property                       | Type    | Details                                         |
| ------------------------------ | ------- | ----------------------------------------------- |
| specificationCode              | int     | The custom industry specification code the event applies to. |
| wageAndSalaryEmployment        | float❔ | Wage-and-salary Employment (the portion of employment that is not proprietors). |
| employeeCompensation           | float❔ | Employee Compensation (wages, salaries, and benefits of wage-and-salary workers). |
| totalOutput                    | float❔ | Total Output (Intermediate Inputs + Total Value Added). |
| intermediateInputs             | float❔ | Intermediate Inputs - purchases of goods and services from other industries (the spending-pattern total). |
| grossOperatingSurplus          | float❔ | The Industry's gross operating surplus. |
| otherTaxOnProductionAndImports | float❔ | Other Taxes on Production and Imports, net of subsidies. |
| isSpendingPatternEdited        | bool    | Whether the spending pattern has been edited from its default. |
| spendingPatternRegionUrid      | int❔   | The URID of the Region whose spending pattern to use, when sourcing the pattern from another Region. |
| isSam                          | bool    | Accepted but ignored for international analyses - the local purchase percentage is never treated as a SAM value here. |
| spendingPatternDatasetId       | int❔   | The Dataset that provides the intermediate-input spending pattern. Defaults to the user's dataset when omitted. |
| spendingPatternValueType       | str     | One of `IntermediateExpenditure` or `Output`.   |
| isLocalEmployeeCompensation    | bool    | Whether the supplied Employee Compensation is a local value. |
| spendingPatternCommodities     | array[Spending Pattern Commodity] | A list of `Spending Pattern Commodity` objects. |

---

## 🌐 Endpoints

- [[Spending Patterns]]
- [[Event Types]]
- [[Household Income Codes]]

- [[Create Event]]
- [[Import Events]]
- [[Get Event]]
- [[Get Events]]
- [[Get Event Types]]
- [[Get Event Specifications]]
- [[Update Event]]
- [[Delete Event]]
