# Aggregation Schemes

🚧

| Property        | Type       | Details                                                                                                                                |
| --------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| id              | int        | The `AggregationSchemeId`.                                                                                                             |
| description     | str        | A description of the Aggregation Scheme.                                                                                               |
| industrySetId   | int        | The [[IndustrySets\|Industry Set]] that the Aggregation Scheme uses.                                                                   |
| householdSetIds | array[int] | All the valid [[HouseholdSets\|Household Set Ids]] for the Aggregation Scheme.                                                         |
| mapCode         | str        |                                                                                                                                        |
| status          | str        | The current status of the Aggregation Scheme's build progress.<br>If this is `"Complete"`, the Scheme is ready to be used for impacts. |

---

## Methods
- [[AggregationSchemeById|Aggregation Scheme by Id]]
- [[AggregationSchemesByIndustrySet|Aggregation Scheme by Industry Set]]
- [[AggregationSchemeIndustryMappings|Aggregation Scheme Industry Mappings]]
- [[AggregationSchemeCommodityMappings|Aggregation Scheme Commodity Mappings]]
- 