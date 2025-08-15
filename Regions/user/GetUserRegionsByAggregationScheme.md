# Get User Regions by Aggregation Scheme

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/user`

Returns a list of all customized and combined user Regions that belong to a specific [[AggregationSchemes|Aggregation Scheme]] and [[Datasets|Dataset]].

| Parameter           | Spec  | Type | Details                                                         |
| ------------------- | ----- | ---- | --------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] to filter by. |
| datasetId           | route | int  | The [[Datasets\|Data Set Id]] to filter by.                     |

---

## 🧾Example

#### 📤 Request

#### 📥 Response