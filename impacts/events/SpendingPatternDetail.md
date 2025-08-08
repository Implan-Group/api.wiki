# Spending Pattern Detail

| Property                | Type  | Details                                    |
| ----------------------- | ----- | ------------------------------------------ |
| coefficient             | float |                                            |
| commodityCode           | int   | [[CommodityCodes]]                         |
| effect                  | str   | One of `Direct`, `Indirect`, or `Induced`. |
| id                      | int❔ |                                            |
| isSamValue              | bool  |                                            |
| localPurchasePercentage | float |                                            |
| commodityDescription    | str   |                                            |
| userSpendingPatternId   | int❔ |                                            |
| isNew                   | bool  |                                            |

---

# Example

```json
// this is just a portion of example data
{
	"coefficient": 0.018976704288428972,
    "commodityCode": 3010,
    "effect": "Indirect",
    "id": null,
    "isSamValue": true,
    "localPurchasePercentage": 1.0,
    "commodityDescription": "All other crops",
    "userSpendingPatternId": null,
    "isNew": false
},
```