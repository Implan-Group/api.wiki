# Aggregation Scheme - Industry Margins

Retrieves the Industry Margins for a specified [[AggregationSchemes|Aggregation Scheme]] and [[Datasets]]

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/115009506007-Margins

---

# `GET /api/v1/margins/{aggregationSchemeId}/{datasetId}/industry-margins`

| Parameter           | Spec  | Type | Details                                                                 |
| ------------------- | ----- | ---- | ----------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the margins apply to. |
| datasetId           | route | int  | The [[Datasets\|Dataset Id]] the margins apply to.                      |

> [!NOTE]
> The response from this endpoint will _not_ be json, it will `utf-8` text that is a [csv](https://en.wikipedia.org/wiki/Comma-separated_values) version of the report.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/margins/14/98/industry-margins`

#### 📥 Response

> ```csv
> Paying Code,Display Description,Margin
> 375,Wholesale - Motor vehicle and motor vehicle parts and supplies,0.237
> 376,Wholesale - Professional and commercial equipment and supplies,0.267
> ```