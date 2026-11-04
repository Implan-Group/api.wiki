# Combine Regions

This endpoint allows for the creation of custom [[Regions]] by combining existing regions.

- Combine at least two Regions, all from the same Dataset. No Region may sit inside another in the same request: a state and one of its counties cannot be combined.
- The `description` names the combined Region in your account. It must not contain any of `& | ; % * ? ! = ' " ^ #`.
- Sending a `description` you already have is safe. With the same Regions, in any order, the API returns the Region it already built, at whatever status it has reached, and builds nothing. With different Regions it answers `422` with a detail saying "You already have a model named '...'. Choose another name."
- A new `description` with Regions you have already combined under another name gets a Region of its own, which shares the earlier build and comes back `Complete` without waiting for one.
- The new Region comes back with a `modelBuildStatus` of `New`. Poll [[Get User Region]] until it is `Complete` before using it; `Error` is terminal. A request with the same name and Regions returns a failed Region again, so delete it in IMPLAN Cloud before building it again.

> [!NOTE]
> Each request here counts against the Region Models limit of 5 model builds a minute; reads do not count. A `429 Too Many Requests` means slow down. See [[Home]].

---

## 🖽 The Combine Regions Object

| Property    | Type       | Details                                                   |
| ----------- | ---------- | --------------------------------------------------------- |
| description | str        | A description for the newly combined region.              |
| hashIds     | array[str] | A list of all the HashIds for all the Regions to combine. |
| urids       | array[int] | A list of all the Urids for all the Regions to combine.   |

---

# `POST /api/v1/region/build/combined/{aggregationSchemeId}`

| Parameter           | Spec  | Type | Details                                                           |
| ------------------- | ----- | ---- | ----------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` the new Region will belong to            |
| body                | body  | json | A `Combine Regions` object that specifies the regions to combine. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/region/build/combined/14`

> ```json
> {
>     "description": "Combined Example",
>     "urids": [
>         1860086,
>         1862917
>     ]
> }
> ```

#### 📥 Response

> ```json
> [
>     {
>         "hashId": "VBB1oBpjmV",
>         "urid": null,
>         "userModelId": 176907,
>         "description": "Combined Example",
>         "modelId": 297812,
>         "modelBuildStatus": "New",
>         "employment": 7659992.305,
>         "output": 1920961640885.675,
>         "valueAdded": 1192730579591.894,
>         "aggregationSchemeId": 14,
>         "datasetId": 124,
>         "datasetDescription": "2024",
>         "fipsCode": "41",
>         "provinceCode": null,
>         "m49Code": null,
>         "regionType": "State",
>         "hasAccessibleChildren": false,
>         "regionTypeDescription": "State",
>         "geoId": "41",
>         "isMrioAllowed": true
>     }
> ]
> ```

---

# `POST /api/v1/region/build/batch/combined/{aggregationSchemeId}`

If you would to create more than one Combined Region at a time, use this batch version of the above endpoint.

| Parameter           | Spec  | Type | Details                                                                     |
| ------------------- | ----- | ---- | --------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Schemes]] the new Region will belong to |
| asBatch             | query | bool❔ | Whether to process the builds as a batch. Defaults to `true`. |
| body                | body  | json | A list of `Combine Region` objects.                                         |

---

# `POST /api/v1/region/build/batch/combined/{aggregationSchemeId}/csv`

If you would like to specify the Regions to be combined with a `csv` file, you can use this endpoint.

| Parameter           | Spec  | Type | Details                                                                       |
| ------------------- | ----- | ---- | ----------------------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Schemes]]\| the new Region will belong to |
| csvFile             | form  | file | A CSV file of the Regions to combine (see below), sent as `multipart/form-data` in a field named `csvFile`. |

Please do not include a header row, just the data for the Regions to be combined:
```csv
description, hashid_1, hashid_2
description, urid_1, hashid_1, urid_2
```

Each row is the definition for a combined region. The first column is the combined Region's description, the second and subsequent columns (as many as needed) should be filled in with the [[HashIds|Regions]] and/or [[Urids|Regions]] that are to be combined in that region.

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/region/build/batch/combined/14/csv`
>
> ```csv
> Combined CSV Example 1,1900806,8qaGd873bX
> Combined CSV Example 2,1909643,W1aQdZjzxj
> ```

#### 📥 Response

> ```json
> []
> ```
