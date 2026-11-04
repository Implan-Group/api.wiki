# Industry Codes by Aggregation Scheme

Returns the [[Industry Codes|Industries]] in an [[Aggregation Scheme|Aggregation Schemes]].

---

# `GET /api/v1/IndustryCodes/{aggregationSchemeId}`

Returns a list of all the Industry Codes that belong to an [[Aggregation Schemes]]. This route takes no query string: the scheme already implies its Industry Set, so an `industrySetId` parameter here is ignored. Use [[Industry Codes by Industry Set]] to choose a set.

| Parameter           | Spec  | Type | Details |
| ------------------- | ----- | ---- | ------- |
| aggregationSchemeId | route | int  | The [[Aggregation Scheme\|Aggregation Schemes]] whose Industry Codes are returned. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/IndustryCodes/14`

#### 📥 Response

> ```json
> [
>     {
>         "id": 5594,
>         "code": 1,
>         "description": "Oilseed farming"
>     },
>     {
>         "id": 5595,
>         "code": 2,
>         "description": "Grain farming"
>     }
> ]
> ```
