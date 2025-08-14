# Aggregation Scheme by Id

Gets an [[AggregationSchemes|Aggregation Scheme]] matching a specified identifier.

---

# `GET /api/v1/aggregationschemes/{aggregationSchemeId}`

| Parameter           | Spec  | Type | Details                              |
| ------------------- | ----- | ---- | ------------------------------------ |
| aggregationSchemeId | route | int  | The Aggregation Scheme's identifier. |

---

## Example:

#### 📤 Request

>- `GET /api/v1/aggregationschemes/1`

#### 📥 Response

>```json
>{
>    "id": 1,
>    "description": "536 Unaggregated",
>    "industrySetId": 2,
>    "householdSetIds": [ 1, 2 ],
>    "mapCode": "US",
>    "status": "Complete"
>}
>```