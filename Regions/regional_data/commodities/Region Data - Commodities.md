# Region Data - Commodities

These endpoints export a built Region's Commodity data.

> [!NOTE]
> Unlike many other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified for any of these endpoints. Failure to specify exactly one of those values will result in an error. [[Industry Commodity Production|Region Data - Industry Commodity Production]] and [[Institution Commodity Demand|Region Data - Institution Commodity Demand]] take `hashId` only.

> [!NOTE]
> All Region Commodity data is also available for Canadian and International Regions. [[Institution Commodity Demand|Region Data - Institution Commodity Demand]] serves them from its own `/can` and `/intl` routes.

---

## 🌐 Endpoints

- [[Region Data - Commodity Exports]]
- [[Region Data - Commodity Imports]]
- [[Region Data - Commodity Industry Demand]]
- [[Region Data - Commodity Institutional Demand]]
- [[Region Data - Commodity Summary]]
- [[Region Data - Commodity Summary Averages]]
- [[Region Data - Commodity Household Demand]]
- [[Region Data - Commodity Local Household Demand]]
- [[Region Data - Industry Commodity Demand]]
- [[Region Data - Commodity Production]]
- [[Region Data - Industry Commodity Production]]
- [[Region Data - Institution Commodity Demand]]
- [[Region Data - Commodity RPC Data]]
