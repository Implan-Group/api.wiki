# Aggregation Scheme by Industry Set

Returns a list of all the [[AggregationSchemes]] that belong to a specified [[GetIndustrySets|Industry Set]].

> [!NOTE]
> This endpoint also returns custom Aggregation Schemes.

---

# `GET /api/v1/aggregationschemes`

This is the same as calling the below endpoint with `industrySetId` equal to the current default US [[GetIndustrySets|Industry Set's Id]].

---

# `GET /api/v1/aggregationschemes?industrySetId={industrySetId}`

Returns a list of all the [[AggregationSchemes]] that belong to an [[GetIndustrySets|Industry Set]], including customs.

| Parameter     | Spec  | Type | Details                                                                                                             |
| ------------- | ----- | ---- | ------------------------------------------------------------------------------------------------------------------- |
| industrySetId | query | int  | The [[GetIndustrySets\|Industry Set Id]] that the resulting [[AggregationSchemes\|Aggregation Scheme]] will belong to. |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/aggregationschemes?industrySetId=2`

#### 📥 Response> 

> ```json
> [
> 	{
> 	    "id": 1,
> 	    "description": "536 Unaggregated",
> 	    "industrySetId": 2,
> 	    "householdSetIds": [ 1, 2 ],
> 	    "mapCode": "US",
> 	    "status": "Complete"
> 	},
> ]
> ```