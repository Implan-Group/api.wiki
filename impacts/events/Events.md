# Events

🔗[Event Types](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types)

All Event Specifications have these properties in common:

| Property        | Type         | Details                                    |
| --------------- | ------------ | ------------------------------------------ |
| id              | guid         | The Event's unique Identifier.             |
| projectId       | guid         | The Event's Project's Identifier.          |
| impactEventType | str          | The Event's [[EventTypes\|Type]]           |
| title           | str          | The name of the Event.                     |
| tags            | array[str]❔ | A list of tags associated with this Event. |

---

## Industry Output Event

[Industry Output Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0SW074GME943S0NNC9)

Additional properties:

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

## Industry Employment Event

[Industry Employment Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0STJ9XDAHKKEXCHKXM)

Additional properties:

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |

## Industry Employee Compensation

[Industry Employee Compensation Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0SVY6EB1NB8JDG2M9J)

Additional properties:

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |

## Industry Proprietor Income

[Industry Proprietor Income Event](https://support.implan.com/hc/en-us/articles/360051441834-Industry-Events#h_01H96ZVT0S88YQ2159Y57KW14H)

Additional properties:

| Property             | Type    | Details                                                      |
| -------------------- | ------- | ------------------------------------------------------------ |
| output               | float❔ |                                                              |
| employment           | float❔ |                                                              |
| employeeCompensation | float❔ |                                                              |
| proprietorIncome     | float❔ |                                                              |
| industryCode         | int     | The [[IndustryCodes\|Code]] for the Industry being effected. |

## Labor Income

[Labor Income Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK4RBM21EPRFG3FT96)
https://support.implan.com/hc/en-us/articles/360052212333-Labor-Income-Events

Additional properties:

| Property        | Type    | Details     |
| --------------- | ------- | ----------- |
| value           | float❔ |             |
| laborIncomeCode | int     | (see below) |

#### Labor Income Codes

| Code | Description           | Notes                            |
| ---- | --------------------- | -------------------------------- |
| 5001 | Employee Compensation | Available for US, Can, and INTL. |
| 6001 | Proprietor Income     | Available for US and Can ONLY.   |

## Industry Contribution Analysis

[Industry Contribution Analysis Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#01JGPHV7BGJDZ1HDN8RN13TQGS)

Additional properties:

| Property           | Type    | Details                                                                     |     |
| ------------------ | ------- | --------------------------------------------------------------------------- | --- |
| output             | float❔ |                                                                             |     |
| industryCode       | int     | The [[IndustryCodes\|Code]] for the Industry being effected.                |     |
| isOutputPercentage | bool    | Whether or not the `output` is expressed as a percentage (from -1.0 to 1.0) |     |

## Household Income

[Household Income Event](https://support.implan.com/hc/en-us/articles/360019638713-Explaining-Event-Types#h_01H96YWKJK5313JE3N2SDN3MFY)
https://support.implan.com/hc/en-us/articles/360052212413-Household-Income-Events

Additional properties:

| Property            | Type    | Details                  |
| ------------------- | ------- | ------------------------ |
| value               | float❔ |                          |
| householdIncomeCode | int     | [[HouseholdIncomeCodes]] |
