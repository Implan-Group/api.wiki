# Batch Regions

As a [[Regions|Region]]'s [[Glossary|identifiers]] and underlying data can change from year to year, accessing batch Regions requires a [[Datasets|Data Set Id]] to filter the available models.
Only purchased Regions will be accessible through this endpoint.

## Response model
| Property    | Type | Details                                                                   |
| ----------- | ---- | ------------------------------------------------------------------------- |
| id          | int  | The Region's Model Identifier, unique only for this [[Datasets\|dataset]] |
| description | str  | The Region's description                                                  |
| regionType  | str  | The Region's [[RegionType]]                                               |

---

## `GET /api/v1/models?datasetId={datasetId}`
```json
[
	// ❗this is only a portion of example data
	{
        "id": 194870,
        "description": "Oregon",
        "regionType": "State"
    },
    {
        "id": 195149,
        "description": "Eau Claire, WI MSA",
        "regionType": "Msa"
    },
]
```