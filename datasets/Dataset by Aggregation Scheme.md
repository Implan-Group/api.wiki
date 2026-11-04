# Dataset by Aggregation Scheme

Returns the [[Datasets]] available for a specified [[Aggregation Scheme|Aggregation Schemes]].

---

# `GET /api/v1/datasets/{aggregationSchemeId}`

Gets a list of all the Datasets that can be used with a particular [[Aggregation Scheme|Aggregation Schemes]]. This is the call to use: Dataset ids belong to one Aggregation Scheme, are meaningless in another, and are not ordered by year, so take the Dataset with `isDefault` true from this list for the scheme you are using.

| Parameter           | Spec  | Type | Details                                               |
|:------------------- |:----- |:---- | ----------------------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` used to filter the Datasets. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/datasets/14`

#### 📥 Response

> ```json
> [
>     {
>         "id": 101,
>         "description": "2001",
>         "isDefault": false
>     },
>     {
>         "id": 124,
>         "description": "2024",
>         "isDefault": true
>     }
> ]
> ```
