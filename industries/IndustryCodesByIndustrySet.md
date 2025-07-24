# `GET /api/v1/IndustryCodes`
- This is the same as calling the below endpoint with `industrySetId` equal to the current default US [[IndustrySets|Industry Set's Id]].

# `GET /api/v1/IndustryCodes?industrySetId={industrySetId}`

Returns a list of all the [[IndustryCodes]] in an [[IndustrySets|IndustrySet]].

| Parameter     | Type | Details                                                                                 |
| ------------- | ---- | --------------------------------------------------------------------------------------- |
| industrySetId | int  | The [[IndustrySets\|Industry Set Id]] that the resulting `IndustryCode` will belong to. |

---

## Example Request

```json
[
	// ❗this is only a portion of example data
    {
        "id": 5594,
        "code": 1,
        "description": "Oilseed farming"
    },
    {
        "id": 5595,
        "code": 2,
        "description": "Grain farming"
    },
]
```
