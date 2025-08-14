# Aggregation Scheme - Commodity Margins

Retrieves the Commodity Margins for a specified [[AggregationSchemes|Aggregation Scheme]] and [[Datasets]]

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/115009506007-Margins

---

# `GET /api/v1/margins/{aggregationSchemeId}/{datasetId}/commodity-margins`

| Parameter           | Spec  | Type | Details                                                                 |
| ------------------- | ----- | ---- | ----------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the margins apply to. |
| datasetId           | route | int  | The [[Datasets\|Dataset Id]] the margins apply to.                      |

> [!NOTE]
> The response from this endpoint will _not_ be json, it will `utf-8` text that is a [csv](https://en.wikipedia.org/wiki/Comma-separated_values) version of the report.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/margins/14/98/commodity-margins`

#### 📥 Response

> ```csv
> Paying Code,Paying Description,Receiving Code,Receiving Description,Margin
> 3002,Grains,3002,Grains,0.5027333468313424
> 3002,Grains,3375,Wholesale services - Motor vehicle and motor vehicle parts and supplies,0
> ```