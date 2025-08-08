# Spending Pattern Commodity

| Property                | Type    | Details                                                                                        |
| ----------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| coefficient             | float❔ |                                                                                                |
| commodityCode           | int     | The [[CommodityCodes\|Code]] of the commodity being affected.                                  |
| commodityDescription    | str     | A description for the Commodity.                                                               |
| localPurchasePercentage | float❔ | The percentage of this Commodity that is purchased locally (defaults to 1.0 = 100%).           |
| isSamValue              | bool    | If an LPP is specified, this must be `false`, set to `true` to use the LPP defined in the SAM. |
| isUserCoefficient       | bool    |                                                                                                |

