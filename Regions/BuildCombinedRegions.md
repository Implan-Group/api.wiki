# Build Combined Regions

This endpoint will allow a user to build multiple combined regions by providing the urids to combine and an aggregation scheme.  Specify the aggregation scheme id in the url, and the list of urids separated by a comma in the body.

---

## `POST /api/v1/region/build/combined/{aggregationSchemeId}`

| Parameter           | Type | Details                                                                         |
| ------------------- | ---- | ------------------------------------------------------------------------------- |
| aggregationSchemeId | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the new Region will belong to |

A json body must be included with Requests to this Endpoint that defines the Region to Combine:

```json
// ❗this is only a portion of example data
{
    "description": "Combined Region #1",
    "urids": [
        2216293,
        2219172,
        2217768
    ]
}
```

| Property    | Type       | Details                                                   |
| ----------- | ---------- | --------------------------------------------------------- |
| description | str        | A description for the newly combined region.              |
| hashids     | array[str] | A list of all the HashIds for all the Regions to combine. |
| urids       | array[int] | A list of all the Urids for all the Regions to combine.   |

### **Note:** either `hashids` or `urids` can to be specified, you may not specify both nor a mix.

---

## Example

### `POST /api/v1/region/build/batch/combined/1`
```json
[
    {
        "description": "Batch Example",
        "urids": [
            1012134,
            1012675
        ]
    }
]
```

```json
[
    {
        "hashId": "VBB1oBpjmV",
        "urid": null,
        "userModelId": 176907,
        "description": "Batch Example",
        "modelId": 297812,
        "modelBuildStatus": "New",
        "employment": 3128947.4409169536,
        "output": 511251288284.0769,
        "valueAdded": 263919560401.47504,
        "aggregationSchemeId": 1,
        "datasetId": 49,
        "datasetDescription": "2017",
        "fipsCode": "45",
        "provinceCode": null,
        "m49Code": null,
        "regionType": "State",
        "hasAccessibleChildren": false,
        "regionTypeDescription": "State",
        "geoId": "45",
        "isMrioAllowed": true
    }
]
```

---

## `POST /api/v1/region/build/batch/combined/{aggregationSchemeId}`

| Parameter           | Type | Details                                                                         |
| ------------------- | ---- | ------------------------------------------------------------------------------- |
| aggregationSchemeId | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the new Region will belong to |

If you would to create more than one Combined Region at a time, use this batch version of the above endpoint. The json included in the Request specifies more than one region:

```json
[
	// ❗this is only a portion of example data
    {
        "description": "Combined Region #1",
        "urids": [
            2216293,
            2219172,
            2217768
        ]
    },
    {
        "description": "Combined Region #2",
        "hashIds": [
            "A2xqMqdLxq",
            "2GbnyE5va4"
        ]
    },
]
```

As with the first endpoint, HashIds _or_ Urids may be specified, but not both. The Response will be a single Region and not a list.

---

## `POST /api/v1/region/build/batch/combined/{aggregationSchemeId}/csv`

| Parameter           | Type | Details                                                                         |
| ------------------- | ---- | ------------------------------------------------------------------------------- |
| aggregationSchemeId | int  | The [[AggregationSchemes\|Aggregation Scheme Id]] the new Region will belong to |

A CSV body must be attached to this request that details how the Regions are to be combined. Please do not include a header row, just the data for the Regions to be combined:
```csv
description, hashid_1, hashid_2
description, urid_1, hashid_1, urid_2
```

Each row is the definition for a combined region. The first column is the combined Region's description, the second and subsequent columns (as many as needed) should be filled in with the [[Glossary#HashId|Hash Ids]] and/or [[Glossary#URID|Urids]] that are to be combined in that region.

### Example CSV:
```csv
combined CSV int3,1685191,5Oad9nJPbZ
combined CSV int4,1685676,W1aQJy8pbj
```

The Response from this endpoint will be the same as the non-CSV batch endpoint (first one listed in this document).