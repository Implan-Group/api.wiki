# `GET /api/v1/aggregationschemes/{aggregationSchemeId}`

Retrieves an [[AggregationSchemes|Aggregation Scheme]] with its identifier.

| Parameter           | Spec  | Type | Details                              |
| ------------------- | ----- | ---- | ------------------------------------ |
| aggregationSchemeId | route | int  | The Aggregation Scheme's identifier. |

---

## Example:

#### Request

- `GET /api/v1/aggregationschemes/1`

#### Response

```json
// ❗this is only example data
{
    "id": 1,
    "description": "536 Unaggregated",
    "industrySetId": 2,
    "householdSetIds": [ 1, 2 ],
    "mapCode": "US",
    "status": "Complete"
}
```

