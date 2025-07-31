# Commodity Mappings

For a custom [[AggregationSchemes|Aggregation Scheme]], returns the mappings of customized commodities to their base IMPLAN commodity code.

| Property           | Type | Details                                 |
| :----------------- | :--- | :-------------------------------------- |
| displayCode        | str  | A display code for the custom Industry. |
| displayDescription | str  | A description for the custom Industry.  |
| codeFrom           | int  |                                         |
| codeTo             | int  |                                         |
| commodityIdFrom    | int  |                                         |
| commodityIdTo      | int  |                                         |

---

# `GET /api/v1/aggregationSchemes/{aggregationSchemeId}/commodity-mapping`

| Parameter           | Spec  | Type | Details                                                                      |
| ------------------- | ----- | ---- | ---------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the industry maps are for. |

---

## Example:

### `GET /api/v1/aggregationSchemes/2127/commodity-mapping`

```json
[
	// ❗this is only a portion of example data
    {
        "displayCode": "3002",
        "displayDescription": "ones",
        "codeFrom": 3001,
        "codeTo": 3001,
        "commodityIdFrom": 1692,
        "commodityIdTo": 1692
    },
]
```