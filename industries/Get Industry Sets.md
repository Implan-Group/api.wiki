# Get Industry Sets

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/360040840994-Picking-an-Industry

---

# `GET /api/v1/industry-sets`

Returns a list of all available Industry Sets.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/industry-sets`

#### 📥 Response

> ```json
> [
> 	{
>         "id": 12,
>         "description": "528 Industries",
>         "defaultAggregationSchemeId": 14,
>         "activeStatus": true,
>         "isDefault": true,
>         "mapTypeId": 1,
>         "isNaicsCompatible": true
>     }
> ]
> ```