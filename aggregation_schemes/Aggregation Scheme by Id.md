# Aggregation Scheme by Id

Gets an [[Aggregation Schemes]] matching a specified identifier.

---

# `GET /api/v1/aggregationSchemes/{aggregationSchemeId}`

| Parameter           | Spec  | Type | Details                              |
| ------------------- | ----- | ---- | ------------------------------------ |
| aggregationSchemeId | route | int  | The Aggregation Scheme's identifier. |

A scheme can be used for impacts only once its `status` is `Complete`. Reading a scheme by id is how to check one you were given: its `industrySetId`, its `mapCode`, and its `status`.

---

## 🧾 Example

#### 📤 Request

>- `GET /api/v1/aggregationSchemes/1`

#### 📥 Response

>```json
> {
>     "id": 1,
>     "description": "536 Unaggregated",
>     "industrySetId": 2,
>     "householdSetIds": [
>         1,
>         2
>     ],
>     "mapCode": "US",
>     "status": "Complete"
> }
>```
