# Spending Patterns

| Property                   | Type       | Details                                    |
| -------------------------- | ---------- | ------------------------------------------ |
| id                         | int❔      |                                            |
| eventId                    | int❔      |                                            |
| isIntermediateExpenditure  | bool       |                                            |
| isSamValue                 | bool       |                                            |
| payingCode                 | int        |                                            |
| title                      | str        |                                            |
| spendingPatternType        | int        |                                            |
| templateType               | str        | [[SpendingPatterns#Spending Pattern Type]] |
| spendingPatternCommodities | array[str] | A list of [[SpendingPatternDetail]].       |


## Spending Pattern Type

- `Industry`
- `Institution`
- `Custom`
- `Household`


---

# `GET /api/v1/impact/spending-patterns/{aggregationSchemeId}/{spendingPatternType}/{specificationCode}`

This endpoint returns the details and commodities for a Spending Pattern.

| Parameter           | Spec  | Type  | Details                                                                     |
| ------------------- | ----- | ----- | --------------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.                |
| spendingPatternType | route | str   | The [[SpendingPatterns#Spending Pattern Type]] to filter by.                |
| specificationCode   | route | int   | The [[GetProjectSpecifications\|Specification Code]] to filter by.          |
| datasetId           | query | int❔ | An optional [[Datasets\|Dataset]] filter, defaults to the newest data year. |
| regionHashId        | query | str❔ | An optional [[Glossary#HashId]] filter.                                     |

> [!NOTE]
> For `Institutional` spending patterns, a `regionHashId` is **required**.

---

## Example

### `GET /api/v1/impact/spending-patterns/8/Industry/1`

```json
// This is only a portion of example data
{
    "id": null,
    "eventId": null,
    "isIntermediateExpenditure": true,
    "isSamValue": true,
    "payingCode": 1,
    "title": "",
    "spendingPatternType": 12,
    "templateType": "Industry",
    "spendingPatternCommodities": [
        {
            "coefficient": 0.17096845865333196,
            "commodityCode": 3001,
            "effect": "Indirect",
            "id": null,
            "isSamValue": true,
            "localPurchasePercentage": 1.0,
            "commodityDescription": "Oilseeds",
            "userSpendingPatternId": null,
            "isNew": false
        },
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