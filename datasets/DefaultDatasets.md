# Default Datasets

---

# `GET /api/v1/datasets`

Get a list of all the available Datasets for the current default [[AggregationSchemes|Aggregation Scheme]].

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/datasets`

#### 📥 Response

> ```json
> [
>     {
>         "id": 105,
>         "description": "2005",
>         "isDefault": false
>     },
>     {
>         "id": 98,
>         "description": "2023",
>         "isDefault": true
>     }
> ]
> ```
