# Events

#### 🔗Links
- [[EventTypes|Event Types]]
- https://support.implan.com/hc/en-us/articles/115009668408-Event
- https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types

---

## 🖽 The base Event Object

| Property        | Type    | Details                                    |
| --------------- | ------- | ------------------------------------------ |
| id              | guid    | The Event's unique Identifier.             |
| projectId       | guid    | The Event's Project's Identifier.          |
| impactEventType | str     | The Event's [[EventTypes\|Type]]           |
| title           | str     | The name of the Event.                     |
| tags            | array❔ | A list of tags associated with this Event. |

> [!NOTE]
> All Event Objects have these properties in common.

---

## 🖽 The Industry Output Event Object

[Industry Output Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0SW074GME943S0NNC9)

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |
| marginType           | str❔   | One of `ProducerPrice` or `PurchaserPrice`.                  |
| percentage           | float❔ |                                                              |
| datasetId            | int❔   |                                                              |

---

## 🖽 The Industry Employment Event Object

[Industry Employment Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0STJ9XDAHKKEXCHKXM)

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |

---

## 🖽 The Industry Employee Compensation Event Object

[Industry Employee Compensation Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0SVY6EB1NB8JDG2M9J)

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |

---

## 🖽 The Industry Proprietor Income Event Object

[Industry Proprietor Income Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0S88YQ2159Y57KW14H)

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |

---

## 🖽 The Labor Income Event Object

[Labor Income Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK4RBM21EPRFG3FT96)
https://support.implan.com/hc/en-us/articles/360052212333-Labor-Income-Events

| Property        | Type    | Details     |
| --------------- | ------- | ----------- |
| value           | float❔ |             |
| laborIncomeCode | int     | (see below) |

#### 📋 Labor Income Codes

| Code | Description           | Notes                            |
| ---- | --------------------- | -------------------------------- |
| 5001 | Employee Compensation | Available for US, Can, and INTL. |
| 6001 | Proprietor Income     | Available for US and Can ONLY.   |

---

## 🖽 The Industry Contribution Analysis Event Object

[Industry Contribution Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#01JGPHV7BGJDZ1HDN8RN13TQGS)

| Property           | Type    | Details                                                                     |     |
| ------------------ | ------- | --------------------------------------------------------------------------- | --- |
| output             | float❔ |                                                                             |     |
| industryCode       | int     | The [[IndustryCodes\|Code]] for the Industry being effected.                |     |
| isOutputPercentage | bool    | Whether or not the `output` is expressed as a percentage (from -1.0 to 1.0) |     |

---

## 🖽 The Household Income Event Object

[[HouseholdIncomeCodes]]
[Household Income Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK5313JE3N2SDN3MFY)
https://support.implan.com/hc/en-us/articles/360052212413-Household-Income-Events

| Property            | Type    | Details                  |
| ------------------- | ------- | ------------------------ |
| value               | float❔ |                          |
| householdIncomeCode | int     | [[HouseholdIncomeCodes]] |

---

## 🖽 The Commodity Output Event Object

[Commodity Ouput Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJKRPD3CR09TRQX5VBV)
https://support.implan.com/hc/en-us/articles/360052212133-Commodity-Events

| Property                | Type       | Details                                                                                                                       |
| ----------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| output                  | float❔    |                                                                                                                               |
| commodityCode           | int        | The [[CommodityCodes\|Commodity]] being affected.                                                                             |
| localPurchasePercentage | float❔    | The percentage of this commodity that is purchased locally (defaults to 1.0 = 100%)                                            |
| isSam                   | bool       | If a Local Purchase Percentage is specified, this must be `false`. Set to `true` to use the purchase percentage from the SAM. |
| datasetId               | int❔      |                                                                                                                               |
| marginType              | str❔      | One of `ProducerPrice` or `PurchaserPrice`.                                                                                   |
| commodities             | array[str] | A list of commodities (see below) being affected.                                                                             |

#### 🖽 The Commodity Object

| Property                | Type    | Details                                                                                        |
| ----------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| commodityCode           | int     | The [[CommodityCodes\|Code]] of the Commodity.                                                 |
| description             | str     | A description for the commodity.                                                               |
| localPurchasePercentage | float❔ | The percentage of this commodity that is purchased locally (defaults to 1.0 = 100%).           |
| isSam                   | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| margin                  | float   |                                                                                                |

---

## 🖽 The Industry Spending Pattern Event Object

[Industry Spending Pattern Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJKC3E506DB7T2V8E26)
https://support.implan.com/hc/en-us/articles/360044770854-Industry-Spending-Pattern-Event

| Property                   | Type    | Details                                                                                                     |
| -------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| output                     | float❔ |                                                                                                             |
| industryCode               | int     | The [[IndustryCodes\|Industry Code]] for the affected Industry.                                             |
| localPurchasePercentage    | float❔ | The percentage of this Industry that is purchased locally (defaults to 1.0 = 100%).                         |
| isSam                      | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM.              |
| spendingPatternDatasetId   | int❔   |                                                                                                             |
| spendingPatternValueType   | str     | One of `IntermediateExpenditure` or `Output`.                                                               |
| spendingPatternCommodities | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🖽 The Institutional Spending Pattern Event Object

[Institutional Spending Pattern Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK8AHYA12S8KEGEHSW)
https://support.implan.com/hc/en-us/articles/360052214053-Institutional-Spending-Pattern-Events

| Property                   | Type    | Details                                                                                                     |
| -------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| value                      | float❔ |                                                                                                             |
| institutionCode            | int     | The [[InstitutionCodes\|Code]] for the Institution being affected.                                          |
| localPurchasePercentage    | float❔ | The percentage of this Institution that is purchased locally (defaults to 1.0 = 100%).                      |
| isSam                      | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM.              |
| spendingPatternDatasetId   | int❔   |                                                                                                             |
| isSpendingPatternEdited    | bool    | Indicates whether this is a custom (edited) Spending Pattern or a default one.                              |
| spendingPatternRegionUrid  | int❔   |                                                                                                             |
| spendingPatternCommodities | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🖽 The Industry Impact Analysis Event Object

[Industry Impact Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJJZ6JGTW5HJS3AEV4H)
https://support.implan.com/hc/en-us/articles/4414451454491-Industry-Impact-Analysis-Detailed-Events

| Property                    | Type    | Details                                                                                                     |
| --------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| industryCode                | int     | The [[IndustryCodes\|Code]] of the Industry being affected.                                                 |
| intermediateInputs          | float❔ |                                                                                                             |
| totalEmployment             | float❔ |                                                                                                             |
| employeeCompensation        | float❔ |                                                                                                             |
| proprietorIncome            | float❔ |                                                                                                             |
| wageAndSalaryEmployment     | float❔ |                                                                                                             |
| proprietorEmployment        | float❔ |                                                                                                             |
| totalLaborIncome            | float❔ |                                                                                                             |
| otherPropertyIncome         | float❔ |                                                                                                             |
| taxOnProductionAndImports   | float❔ |                                                                                                             |
| localPurchasePercentage     | float❔ |                                                                                                             |
| totalOutput                 | float❔ |                                                                                                             |
| isSam                       | bool    |                                                                                                             |
| spendingPatternDatasetId    | int❔   |                                                                                                             |
| spendingPatternValueType    | str     | One of `IntermediateExpenditure` or `Output`.                                                               |
| isLocalEmployeeCompensation | bool    |                                                                                                             |
| isFteEmployment             | bool    |                                                                                                             |
| isWageAndSalary             | bool    |                                                                                                             |
| spendingPatternCommodities  | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🖽 The Custom Industry Impact Analysis Event Object

[Custom Industry Impact Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJJZ6JGTW5HJS3AEV4H)
https://support.implan.com/hc/en-us/articles/26599460211739-Industry-Impact-Analysis-Custom-Events

| Property                    | Type    | Details                                                                                                     |
| --------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| specificationCode           | int     |                                                                                                             |
| intermediateInputs          | float❔ |                                                                                                             |
| totalEmployment             | float❔ |                                                                                                             |
| employeeCompensation        | float❔ |                                                                                                             |
| proprietorIncome            | float❔ |                                                                                                             |
| wageAndSalaryEmployment     | float❔ |                                                                                                             |
| proprietorEmployment        | float❔ |                                                                                                             |
| totalLaborIncome            | float❔ |                                                                                                             |
| otherPropertyIncome         | float❔ |                                                                                                             |
| taxOnProductionAndImports   | float❔ |                                                                                                             |
| localPurchasePercentage     | float❔ |                                                                                                             |
| totalOutput                 | float❔ |                                                                                                             |
| isSam                       | bool    |                                                                                                             |
| spendingPatternDatasetId    | int❔   |                                                                                                             |
| spendingPatternValueType    | str     | One of `IntermediateExpenditure` or `Output`.                                                               |
| isLocalEmployeeCompensation | bool    |                                                                                                             |
| isFteEmployment             | bool    |                                                                                                             |
| isWageAndSalary             | bool    |                                                                                                             |
| spendingPatternCommodities  | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🖽 The Custom Spending Pattern Event Object

[Custom Spending Pattern Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJKHARPDE8415T4P4CY)
https://support.implan.com/hc/en-us/articles/16580444815515-Custom-Spending-Pattern

| Property                   | Type    | Details                                                                                                     |
| -------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| value                      | float❔ |                                                                                                             |
| specificationCode          | int     |                                                                                                             |
| isSpendingPatternEdited    | bool    |                                                                                                             |
| spendingPatternRegionUrid  | int❔   |                                                                                                             |
| spendingPatternDatasetId   | int❔   |                                                                                                             |
| spendingPatternValueType   | str     | One of `IntermediateExpenditure` or `Output`.                                                               |
| spendingPatternCommodities | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🖽 The International Industry Impact Analysis Event Object

https://support.implan.com/hc/en-us/articles/18728632236571-IMPLAN-International-Data

| Property                       | Type    | Details                                                                                                     |
| ------------------------------ | ------- | ----------------------------------------------------------------------------------------------------------- |
| industryCode                   | int     | The [[IndustryCodes\|Code]] of the Industry being affected.                                                 |
| wageAndSalaryEmployment        | float❔ |                                                                                                             |
| employeeCompensation           | float❔ |                                                                                                             |
| totalOutput                    | float❔ |                                                                                                             |
| intermediateInputs             | float❔ |                                                                                                             |
| grossOperatingSurplus          | float❔ |                                                                                                             |
| otherTaxOnProductionAndImports | float❔ |                                                                                                             |
| isSpendingPatternEdited        | bool    |                                                                                                             |
| spendingPatternRegionUrid      | int❔   |                                                                                                             |
| isSam                          | bool    |                                                                                                             |
| spendingPatternDatasetId       | float❔ |                                                                                                             |
| spendingPatternValueType       | str     | One of `IntermediateExpenditure` or `Output`.                                                               |
| isLocalEmployeeCompensation    | bool    |                                                                                                             |
| spendingPatternCommodities     | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🖽 The Custom International Industry Impact Analysis Event Object

https://support.implan.com/hc/en-us/articles/18728632236571-IMPLAN-International-Data

| Property                       | Type    | Details                                                                                                     |
| ------------------------------ | ------- | ----------------------------------------------------------------------------------------------------------- |
| specificationCode              | int     |                                                                                                             |
| wageAndSalaryEmployment        | float❔ |                                                                                                             |
| employeeCompensation           | float❔ |                                                                                                             |
| totalOutput                    | float❔ |                                                                                                             |
| intermediateInputs             | float❔ |                                                                                                             |
| grossOperatingSurplus          | float❔ |                                                                                                             |
| otherTaxOnProductionAndImports | float❔ |                                                                                                             |
| isSpendingPatternEdited        | bool    |                                                                                                             |
| spendingPatternRegionUrid      | int❔   |                                                                                                             |
| isSam                          | bool    |                                                                                                             |
| spendingPatternDatasetId       | float❔ |                                                                                                             |
| spendingPatternValueType       | str     | One of `IntermediateExpenditure` or `Output`.                                                               |
| isLocalEmployeeCompensation    | bool    |                                                                                                             |
| spendingPatternCommodities     | array   | A list of [[SpendingPatterns#🖽 The Spending Pattern Commodity Object\|Spending Pattern Commodity]] objects. |

---

## 🌐 Endpoints

- [[SpendingPatterns|Spending Patterns]]

- [[CreateEvent]]
- [[DeleteEvent]]
- [[GetEvent]]
- [[GetEventTypes]]
- [[GetEvents]]
- [[GetEventSpecifications]]
- [[HouseholdIncomeCodes]]
- [[ImportEvents]]
- [[UpdateEvent]]