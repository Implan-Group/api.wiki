# Regions - Build Batch

This endpoint provides a way to build multiple [[Regions]] at once.

> [!WARNING]
> Only Regions that needed to be built will be returned from this endpoint; any existing Regions will not be returned.

---

# `POST /api/v1/region/build/batch/{aggregationSchemeId}`

| Parameter           | Spec  | Type | Details                                                                                |
| ------------------- | ----- | ---- | -------------------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the new Region will belong to        |
| body                | body  | str  | A list of [[Glossary#Regional Identifiers]] for all the Regions to build and retrieve. |

---

## 🧾Example

#### 📤 Request

> `POST /api/v1/region/build/batch/1`

> ```json
> [
>     "yDxXX13pxJ",
>     "A2xqMqdLxq"
> ]
> ```

#### 📥 Response

> ```json
> []
> ```