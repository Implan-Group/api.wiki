# Datasets by Aggregation Scheme

---

# `GET /api/v1/datasets/{aggregationSchemeId}`

Gets a list of all the Datasets that can be used with a particular [[AggregationSchemes|Aggregation Scheme]].

| Parameter           | Spec  | Type | Details                                                                         |
|:------------------- |:----- |:---- | ------------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Schemes\|Aggregation Scheme Id]] used to filter the Datasets. |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/datasets/1`

#### 📥 Response

> ```json
> [
>     {
>         "id": 60,
>         "description": "2001",
>         "isDefault": false
>     },
>     {
>         "id": 96,
>         "description": "2022",
>         "isDefault": true
>     }
> ]
> ```