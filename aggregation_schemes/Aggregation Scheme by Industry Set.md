# Aggregation Scheme by Industry Set

Returns a list of all the [[Aggregation Schemes]] that belong to a specified [[Industry Set|Industries]].

> [!NOTE]
> This endpoint also returns custom Aggregation Schemes.

---

# `GET /api/v1/aggregationSchemes`

Returns every Aggregation Scheme you can use, standard and custom, across all Industry Sets. It does not filter to the default Industry Set; pass `industrySetId`, below, for that.

---

# `GET /api/v1/aggregationSchemes?industrySetId={industrySetId}`

Returns a list of all the [[Aggregation Schemes]] that belong to an `Industry Set` including customs.

| Parameter     | Spec  | Type | Details                                                                  |
| ------------- | ----- | ---- | ------------------------------------------------------------------------ |
| industrySetId | query | int  | The `Industry Set` that the resulting Aggregation Scheme will belong to. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/aggregationSchemes?industrySetId=2`

#### 📥 Response

> ```json
> [
>     {
>         "id": 1,
>         "description": "536 Unaggregated",
>         "industrySetId": 2,
>         "householdSetIds": [
>             1,
>             2
>         ],
>         "mapCode": "US",
>         "status": "Complete"
>     }
> ]
> ```
