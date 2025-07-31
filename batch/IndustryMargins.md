# `GET /api/v1/margins/{aggregationSchemeId}/{datasetId}/industry-margins`

Retrieves the [Industry Margins](https://support.implan.com/hc/en-us/articles/115009506007-Margins) for a particular [[AggregationSchemes|Aggregation Scheme]] and [[Datasets|Dataset]] combination.

> [!Info]
> The response from this endpoint will _not_ be json, it will `utf-8` text that is a [csv](https://en.wikipedia.org/wiki/Comma-separated_values) version of the report.

| Parameter           | Spec  | Type | Details                                                                 |
| ------------------- | ----- | ---- | ----------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the margins apply to. |
| datasetId           | route | int  | The [[Datasets\|Dataset Id]] the margins apply to.                      |

---

## Example:

### `GET /api/v1/margins/14/98/industry-margins`

```csv
# ❗this is only a portion of example data
Paying Code,Display Description,Margin
375,Wholesale - Motor vehicle and motor vehicle parts and supplies,0.237
376,Wholesale - Professional and commercial equipment and supplies,0.267
```