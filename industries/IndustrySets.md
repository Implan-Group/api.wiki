# Industry Sets

🔗[IMPLAN Industries](https://support.implan.com/hc/en-us/articles/360040840994-Picking-an-Industry)

An Industry Set is a particular grouping of all the Industries in a [[definitions/RegionTypes#Country|Country]].


## `IndustrySet` Model
| Property                   | Type  | Details                                                                                                                                   |
| :------------------------- | :---- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| id                         | int   | The Industry Set's Identifier, often referred to as the `IndustrySetId`.                                                                  |
| description                | str   | A description of the Industry Set.                                                                                                        |
| defaultAggregationSchemeId | int❔  | A possible default [[AggregationSchemes#`AggregationSchemeId`\|AggregationSchemeId]] for this Industry Set, if one exists.                |
| activeStatus               | bool❔ | If `true`, this Industry Set is actively being supported.<br>If `null` or `false`, this Industry Set has been depreciated.                |
| isDefault                  | bool❔ | If `true`, this is the default Industry Set for the US.<br>If `null` or `false`, this is not the default Industry Set for the US.         |
| mapTypeId                  | int   |                                                                                                                                           |
| isNaicsCompatible          | bool  | Whether or not this Industry Set is compatible with [NAICS](https://en.wikipedia.org/wiki/North_American_Industry_Classification_System). |

 ---

## `GET /api/v1/industry-sets`

```json
[
	// ❗this is only a portion of example data
	{
        "id": 12,
        "description": "528 Industries",
        "defaultAggregationSchemeId": 14,
        "activeStatus": true,
        "isDefault": true,
        "mapTypeId": 1,
        "isNaicsCompatible": true
    }
]
```