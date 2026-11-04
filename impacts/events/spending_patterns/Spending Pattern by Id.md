# Spending Pattern by Id

Returns a Spending Pattern's detail and its Commodities.

---

# `GET /api/v1/impact/spending-patterns/{aggregationSchemeId}/{spendingPatternType}/{specificationCode}`

This endpoint returns the details and commodities for a Spending Pattern.

| Parameter           | Spec  | Type  | Details                                                         |
| ------------------- | ----- | ----- | --------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.                          |
| spendingPatternType | route | str   | The [[Spending Pattern Type\|Spending Patterns#-spending-pattern-types]] to filter by.   |
| specificationCode   | route | int   | The `Specification Code` to filter by.                          |
| datasetId           | query | int❔ | An optional `Dataset` filter, defaults to the newest data year. |
| regionHashId        | query | str❔ | An optional `Hashid` filter.                                    |

> [!NOTE]
> For `Institutional` spending patterns, a `regionHashId` is **required**.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/spending-patterns/8/Industry/1`

#### 📥 Response

> ```json
> {
>     "id": null,
>     "eventId": null,
>     "isIntermediateExpenditure": true,
>     "isSamValue": true,
>     "payingCode": 1,
>     "title": "",
>     "spendingPatternType": 12,
>     "templateType": "Industry",
>     "spendingPatternCommodities": [
>         {
>             "coefficient": 0.17096845865333196,
>             "commodityCode": 3001,
>             "effect": "Indirect",
>             "id": null,
>             "isSamValue": true,
>             "localPurchasePercentage": 1.0,
>             "commodityDescription": "Oilseeds",
>             "userSpendingPatternId": null,
>             "isNew": false
>         },
>         {
>             "coefficient": 0.018976704288428972,
>             "commodityCode": 3010,
>             "effect": "Indirect",
>             "id": null,
>             "isSamValue": true,
>             "localPurchasePercentage": 1.0,
>             "commodityDescription": "All other crops",
>             "userSpendingPatternId": null,
>             "isNew": false
>         }
>     ]
> }
> ```
