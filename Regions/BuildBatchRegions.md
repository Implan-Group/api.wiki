# Build Batch Regions

This endpoint will allow a user to batch build single regions by urid and aggregation scheme.  Specify the aggregation scheme id in the url, and the urid or list of urids separated by a comma in the body.

## `POST /api/v1/region/build/batch/{aggregationSchemeId}`

| Parameter           | Type | Details                                                                         |
| ------------------- | ---- | ------------------------------------------------------------------------------- |
| aggregationSchemeId | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the new Region will belong to |
|                     |      |                                                                                 |

A json body must be included with this Request that specifies a list of [[Glossary#HashId|Hash Ids]] or [[Glossary#URID|URIDs]] that will be built:

```json
[
    "yDxXX13pxJ",
    "A2xqMqdLxq"
]
```

The Response from this Endpoint is a list of the specified Regions that needed to be built. If any or all of the specified Regions have already been built, they will not be returned in the response.

---

## Example

### `POST /api/v1/region/build/batch/1`
```json
[
    "yDxXX13pxJ",
    "A2xqMqdLxq"
]
```

```json
[]
```