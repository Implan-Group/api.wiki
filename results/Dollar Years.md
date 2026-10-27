# Dollar Years

Returns the Dollar Years available for an [[Aggregation Scheme|Aggregation Schemes]] and [[Dataset|Datasets]].

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/360038800833-Dollar-Year

---

# `GET /api/v1/dollarYears/{aggregationSchemeId}/{datasetId}`

This endpoint provides a list of possible Dollar Year Deflators that can be applied to other results.

| Parameter           | Spec  | Type | Details                                |
| ------------------- | ----- | ---- | -------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by. |
| datasetId           | route | int  | The `Dataset` to filter by.            |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/dollarYears/14/119`

#### 📥 Response

> ```json
> [
>     1997,
>     1998,
>     1999,
>     2000,
>     2001,
>     2056,
>     2057,
>     2058,
>     2059,
>     2060
> ]
> ```
