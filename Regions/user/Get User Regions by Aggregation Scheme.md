# Get User Regions by Aggregation Scheme

---

# `GET /api/v1/region/{aggregationSchemeId}/{datasetId}/user`

Returns a list of all customized and combined user Regions that belong to a specific [Aggregation Scheme](Aggregation Schemes) and [Dataset](Datasets).

| Parameter           | Spec  | Type | Details                                |
| ------------------- | ----- | ---- | -------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by. |
| datasetId           | route | int  | The `Dataset` to filter by.            |

---

## 🧾Example

#### 📤 Request

#### 📥 Response