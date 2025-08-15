# Aggregation Schemes

These are all the endpoints that interact with Aggregation Schemes.

The `Aggregation Scheme Id` is an `int` value.

#### 🔗Links
https://support.implan.com/hc/en-us/articles/115009666348-Aggregation
https://support.implan.com/hc/en-us/articles/360043232993-Industry-Aggregation

---

## 🖽 The Aggregation Scheme Object

| Property        | Type       | Details                                                                                                                             |
| --------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| id              | int        | The `AggregationSchemeId`.                                                                                                          |
| description     | str        | A description of the Aggregation Scheme.                                                                                            |
| industrySetId   | int        | The [[GetIndustrySets\|Industry Set]] that the Aggregation Scheme uses.                                                                |
| householdSetIds | array[int] | All the valid [[HouseholdSets\|Household Set Ids]] for the Aggregation Scheme.                                                      |
| mapCode         | str        |                                                                                                                                     |
| status          | str        | The current status of the Aggregation Scheme's build progress. If this is `"Complete"`, the Scheme is ready to be used for impacts. |

---

## 🌐 Endpoints

- [[AggregationSchemeById|Aggregation Scheme by Id]]
- [[AggregationSchemesByIndustrySet|Aggregation Scheme by Industry Set]]
- [[AggregationSchemeIndustryMappings|Aggregation Scheme Industry Mappings]]
- [[AggregationSchemeCommodityMappings|Aggregation Scheme Commodity Mappings]]
- [[CustomAggregationScheme|Custom Aggregation Schemes]]
- [[AggregationSchemeCommodityMargins|Aggregation Scheme Commodity Margins]]
- [[AggregationSchemeIndustryMargins|Aggregation Scheme Industry Margins]]
- 

