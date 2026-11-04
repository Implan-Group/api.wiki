# Dataset by Id

Returns the [[Datasets]] available for the current default [[Aggregation Scheme|Aggregation Schemes]].

---

# `GET /api/v1/datasets`

Get a list of all the available Datasets for the current default [[Aggregation Schemes]]. The response does not say which scheme it answered for, so prefer [[Dataset by Aggregation Scheme]], which names the scheme the ids belong to.

---

## 🧾 Example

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
>         "id": 124,
>         "description": "2024",
>         "isDefault": true
>     }
> ]
> ```
