# Build Batch Regions

This endpoint provides a way to build multiple [[Regions]] at once.

> [!NOTE]
> Each request here counts as one build against the Region Models limit of 5 model builds a minute, however many Regions it carries, so use this endpoint to build more than five Regions at once. Reads do not count. A `429 Too Many Requests` means slow down. See [[Home]].

> [!WARNING]
> Only Regions that needed to be built will be returned from this endpoint; any existing Regions will not be returned.

---

# `POST /api/v1/region/build/batch/{aggregationSchemeId}`

| Parameter           | Spec  | Type | Details                                                                     |
| ------------------- | ----- | ---- | --------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` the new Region will belong to                      |
| body                | body  | str  | A list of `Regional Identifiers` for all the Regions to build and retrieve. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/region/build/batch/14`

> ```json
> [
>     "Rgxp47ZPxK",
>     "4Yx925GQao"
> ]
> ```

#### 📥 Response

> ```json
> []
> ```
