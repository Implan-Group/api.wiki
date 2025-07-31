# Custom Aggregation Schemes

It is possible to define your own custom Aggregation Scheme.
Just like in the IMPLAN Cloud platform, not all Industry Codes must be defined as part of a Sector. Any unmapped industries will automatically be added as-is to the Custom Aggregation Scheme.

## Custom Aggregation Scheme Model

| Property      | Type                        | Details                                                           |
| :------------ | :-------------------------- | :---------------------------------------------------------------- |
| description   | str                         | A description for the custom Aggregation Scheme.                  |
| industrySetId | int                         | The [[IndustrySets\|Industry Set Id]] for the Aggregation Scheme. |
| groups        | array[customAggGroup] | A list of the customized Aggregation Scheme Groupings.            |

## Custom Aggregation Grouping Model

| Property    | Type                   | Details                                              |
| :---------- | :--------------------- | :--------------------------------------------------- |
| description | str                    | A description for the custom Aggregation Grouping.   |
| sectors     | array[customAggSector] | A list of the customized Aggregation Scheme Sectors. |

## Custom Aggregation Sectoring Model

| Property    | Type | Details                                               |
| :---------- | :--- | :---------------------------------------------------- |
| description | str  | A description for the custom Aggregation Sector.      |
| code        | int  | The [[IndustryCodes\|Industry Code]] for this sector. |

---
# `POST /api/v1/aggregationSchemes/create-custom-industry-aggregation-scheme`

Returns a single `int`, the newly created Aggregation Scheme's Id.
A custom Aggregation Scheme takes some time to build and process, see [[AggregationSchemeDetails]].

---

## Example:

### `POST /api/v1/aggregationSchemes/create-custom-industry-aggregation-scheme`

```json
// ❗this is only a portion of example data
{
    "description": "Example Custom Aggregation Scheme",
    "industrysetid": 2,
    "groups": [
        {
            "description": "Agg Grouping #1",
            "sectors": [
                {
                    "description": "G01S01",
                    "code": 1
                },
                {
                    "description": "G01S02",
                    "code": 2
                }
            ]
        },
        {
            "description": "Agg Grouping #2",
            "sectors": [
                {
                    "description": "G02S01",
                    "code": 3
                },
                {
                    "description": "G02S02",
                    "code": 4
                }
            ]
        }
    ]
}
```