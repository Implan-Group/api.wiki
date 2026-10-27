# Get Region Types

Returns the Region Types that the other Region endpoints accept as a filter.

---

# `GET /api/v1/region/RegionTypes`

Returns a list of all valid [[Region Types|Regions#-region-types]] that can be used for Region Type filtering in other Regional endpoints.

---

## 🧾 Example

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
