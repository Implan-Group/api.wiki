# `GET /api/v1/dollarYears/{aggregationSchemeId}/{datasetId}`

This endpoint provides a list of possible Dollar Year Deflators that can be applied to other results.

https://support.implan.com/hc/en-us/articles/360038800833-Dollar-Year

| Parameter           | Spec  | Type | Details                                                      |
| ------------------- | ----- | ---- | ------------------------------------------------------------ |
| aggregationSchemeId | route | int  | The [[AggregationSchemes\|Aggregation Scheme]] to filter by. |
| datasetId           | route | int  | The [[Datasets\|Dataset]] to filter by.                      |

---

## Example

### `GET /api/v1/dollarYears/14/119`

```json
// this is only a portion of example data
[
    1997,
    1998,
    1999,
    2000,
    2001,
	...
    2056,
    2057,
    2058,
    2059,
    2060
]
```