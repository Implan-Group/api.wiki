# Get Region Types

---

# `GET /api/v1/region/RegionTypes

Returns a list of all valid [[Regions#📋Region Types]] that can be used for Region Type filtering in other Regional endpoints.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/region/RegionTypes`

#### 📥 Response

> ```json
> [
>     "Country",
>     "State",
>     "Msa",
>     "County",
>     "CongressionalDistrict",
>     "Zipcode"
> ]
> ```
