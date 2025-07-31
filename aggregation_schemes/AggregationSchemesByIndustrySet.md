# `GET /api/v1/aggregationschemes`
- This is the same as calling the below endpoint with `industrySetId` equal to the current default US [[IndustrySets|Industry Set's Id]].

# `GET /api/v1/aggregationschemes?industrySetId={industrySetId}`

Returns a list of all the [[AggregationSchemes]] that belong to an [[IndustrySets|Industry Set]], including customs.

| Parameter     | Spec  | Type | Details                                                                                                             |
| ------------- | ----- | ---- | ------------------------------------------------------------------------------------------------------------------- |
| industrySetId | query | int  | The [[IndustrySets\|Industry Set Id]] that the resulting [[AggregationSchemes\|Aggregation Scheme]] will belong to. |

---

## Example:

### `GET /api/v1/aggregationschemes?industrySetId=2`

```json
[
	// ❗this is only a portion of example data
	{
	    "id": 1,
	    "description": "536 Unaggregated",
	    "industrySetId": 2,
	    "householdSetIds": [ 1, 2 ],
	    "mapCode": "US",
	    "status": "Complete"
	},
]
```
