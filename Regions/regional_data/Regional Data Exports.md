# Regional Data Exports

All of these endpoints retrieve Regional Data from Built Models.

A Region whose model has not finished building, or was never requested, answers `409 Conflict` with the title "Model not built". Check that the Region's `modelBuildStatus` is `Complete`, or build it first, then ask again.

The responses are almost always as [csv](https://en.wikipedia.org/wiki/Comma-separated_values) data (as `utf-8` text), and should be expected as such unless otherwise mentioned.

Occasionally it will be a [zip](https://en.wikipedia.org/wiki/ZIP_(file_format)) file containing multiple csv files.

> [!CAUTION]
> Unless otherwise specified, these endpoints are limited to US Regions. Attempting to use the endpoints with non-US Regions may fail or return incorrectly formatted reports.
> Look for other ⚠ blocks in endpoint documentation for further information.

---

## 🌐 Endpoints

- [[Region Data - Commodities]]
- [[Region Data - Environmental]]
- [[Region Data - Industrial]]
- [[Region Data - Multipliers]]
- [[Region Data - Occupational]]
- [[Region Data - SAM]]
- [[Region Data - GAMS]]
- [[Region Data - Area Demographics]]
