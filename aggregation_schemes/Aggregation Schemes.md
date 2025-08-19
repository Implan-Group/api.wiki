# Aggregation Schemes

These are all the endpoints that interact with Aggregation Schemes.

The `Aggregation Scheme Id` is an `int` value.

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/115009666348-Aggregation
- https://support.implan.com/hc/en-us/articles/360043232993-Industry-Aggregation

---

## 🖽 The Aggregation Scheme Object

| Property        | Type       | Details                                                                                                                             |
| --------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| id              | int        | The `AggregationSchemeId`.                                                                                                          |
| description     | str        | A description of the Aggregation Scheme.                                                                                            |
| industrySetId   | int        | The `Industry Set` that the Aggregation Scheme uses.                                                                                |
| householdSetIds | array[int] | All the valid `Household Set` identifiers for the Aggregation Scheme.                                                               |
| mapCode         | str        |                                                                                                                                     |
| status          | str        | The current status of the Aggregation Scheme's build progress. If this is `"Complete"`, the Scheme is ready to be used for impacts. |

---

## 🌐 Endpoints

- [[Aggregation Scheme by Id]]
- [[Aggregation Scheme by Industry Set]]

- [[Aggregation Scheme - Industry Mappings]]
- [[Aggregation Scheme - Commodity Mappings]]
- [[Aggregation Scheme - Customization]]
- [[Aggregation Scheme - Commodity Margins]]
- [[Aggregation Scheme - Industry Margins]]
- 

