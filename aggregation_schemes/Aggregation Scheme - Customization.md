# Aggregation Scheme - Customization

Use these endpoints to define your own customized [[Aggregation Schemes]]

> [!NOTE]
> Just like in IMPLAN Cloud, not all Industry Codes must be defined as part of a sector.
> Any unmapped industries will automatically be added as-is to the custom scheme.

---

## 🖽 The Custom Aggregation Scheme Object

| Property      | Type  | Details                                          |
|:------------- |:----- |:------------------------------------------------ |
| description   | str   | A description for the custom Aggregation Scheme. |
| industrySetId | int   | The `Industry Set` for the Aggregation Scheme.   |
| groups        | array[Custom Aggregation Grouping] | A list of `Custom Aggregation Grouping` objects. |

---

## 🖽 The Custom Aggregation Grouping Object

| Property    | Type  | Details                                            |
|:----------- |:----- |:-------------------------------------------------- |
| description | str   | A description for the custom Aggregation Grouping. |
| sectors     | array[Custom Aggregation Sectoring] | A list of `Custom Aggregation Sectoring` objects.  |

---

## 🖽 The Custom Aggregation Sectoring Object

| Property    | Type | Details                                          |
|:----------- |:---- |:------------------------------------------------ |
| description | str  | A description for the custom Aggregation Sector. |
| code        | int  | The `Industry Code` for this sector.             |

---

# `POST /api/v1/aggregationSchemes/create-custom-industry-aggregation-scheme`

Returns the `int` identifier of the newly created custom aggregation scheme.
Use [[Aggregation Scheme by Id]] to retrieve all the details of the new scheme.

| Parameter | Spec | Type | Details |
| --------- | ---- | ---- | ------- |
| body      | body | json | A [[Custom Aggregation Scheme\|Aggregation Scheme - Customization#-the-custom-aggregation-scheme-object]] object. |

> [!WARNING]
> Custom aggregation schemes take time to build and process.
> Until the scheme's `status` is `Complete` it cannot be used.

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/aggregationSchemes/create-custom-industry-aggregation-scheme`

> ```json
> {
>     "description": "Example Custom Aggregation Scheme",
>     "industrysetid": 2,
>     "groups": [
>         {
>             "description": "Agg Grouping No1",
>             "sectors": [
>                 {
>                     "description": "G01S01",
>                     "code": 1
>                 },
>                 {
>                     "description": "G01S02",
>                     "code": 2
>                 }
>             ]
>         },
>         {
>             "description": "Agg Grouping No2",
>             "sectors": [
>                 {
>                     "description": "G02S01",
>                     "code": 3
>                 },
>                 {
>                     "description": "G02S02",
>                     "code": 4
>                 }
>             ]
>         }
>     ]
> }
> ```

#### 📥 Response

> `1429`
