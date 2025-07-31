# `GET /api/v1/aggregationschemes/{aggregationSchemeId}`

Returns the [[AggregationSchemes|Aggregation Scheme]] with the given `aggregationSchemeId`.

| Parameter           | Spec  | Type | Details                                                                     |
| ------------------- | ----- | ---- | --------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] for the Scheme to return. |

---

## Example:

### `GET /api/v1/aggregationschemes/1`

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
