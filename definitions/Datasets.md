# Datasets

IMPLAN models vary based on annual data sets. In order to provider the correct list of Regions and Industries, these API endpoints will provide available data sets.
It is recommended to cache this data, as it does not change frequently.
As new data becomes available, IMPLAN will update the `default` Data Set that is returned.

> [!Info]
> The proper term is `Dataset` or `dataset`, _not_ `DataSet` nor `dataSet`.

| Property    | Type | Details                                                     |
| :---------- | :--- | :---------------------------------------------------------- |
| id          | int  | The identifier of this particular Dataset                   |
| description | str  | A brief description of the Dataset, usually just the year   |
| isDefault   | bool | Whether or not this is the default Dataset used for impacts |
 
---

## `GET /api/v1/datasets`

Get a list of all the available Datasets for the current default Aggregation Scheme.

### Example

```json
[
	// ❗this is only a portion of example data
    {
        "id": 105,
        "description": "2005",
        "isDefault": false
    },
    {
        "id": 98,
        "description": "2023",
        "isDefault": true
    }
]
```

---

## `GET /api/v1/datasets/{aggregationSchemeId}`

Gets a list of all the Datasets that can be used with a particular [[AggregationSchemes|Aggregation Scheme]].

| Parameter           | Spec  | Type | Details                                                                         |
|:------------------- |:----- |:---- | ------------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Schemes\|Aggregation Scheme Id]] used to filter the Datasets. |

### Example

```json
[
	// ❗this is only a portion of example data
    {
        "id": 60,
        "description": "2001",
        "isDefault": false
    },
    {
        "id": 96,
        "description": "2022",
        "isDefault": true
    }
]
```