# Datasets

IMPLAN models vary based on annual data sets. In order to provider the correct list of [[Regions]] and Industries, these API endpoints will provide available data sets.
It is recommended to cache this data, as it does not change frequently.
As new data becomes available, IMPLAN will update the `default` Dataset that is returned.
Dataset ids belong to one [[Aggregation Scheme|Aggregation Schemes]] and are not ordered by year, so read them per scheme with [[Dataset by Aggregation Scheme]].

> [!NOTE]
> The proper term is `Dataset` or `dataset`, _not_ `DataSet` nor `dataSet`.

---

## 🖽 The Dataset Object

| Property    | Type | Details                                                     |
| :---------- | :--- | :---------------------------------------------------------- |
| id          | int  | The identifier of this particular Dataset                   |
| description | str  | A brief description of the Dataset, usually just the year   |
| isDefault   | bool | Whether or not this is the default Dataset used for impacts |

---

## 🌐 Endpoints

- [[Dataset by Id]]
- [[Dataset by Aggregation Scheme]]
