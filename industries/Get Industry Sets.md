# Get Industry Sets

Returns every available Industry Set.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/360040840994-Picking-an-Industry

---

# `GET /api/v1/industry-sets`

Returns a list of all available Industry Sets. There is no endpoint for a single Industry Set; filter this list.

The current United States Industry Set is the one with `isDefault` true, and its `defaultAggregationSchemeId` is the Aggregation Scheme to use by default.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/industry-sets`

#### 📥 Response

> ```json
> [
>     {
>         "id": 12,
>         "description": "528 Industries (latest US)",
>         "defaultAggregationSchemeId": 14,
>         "activeStatus": true,
>         "isDefault": true,
>         "mapTypeId": 1,
>         "isNaicsCompatible": true
>     }
> ]
> ```
