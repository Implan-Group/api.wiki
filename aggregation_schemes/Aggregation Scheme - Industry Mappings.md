# Aggregation Scheme - Industry Mappings

For custom [[Aggregation Schemes]], returns the mappings of customized industries to their base IMPLAN code.

---

## 🖽 The Industry Mapping Object

| Property           | Type | Details                                 |
| :----------------- | :--- | :-------------------------------------- |
| displayCode        | str  | A display code for the custom Industry. |
| displayDescription | str  | A description for the custom Industry.  |
| codeFrom           | int  | The first base IMPLAN industry code in the mapped range. |
| codeTo             | int  | The last base IMPLAN industry code in the mapped range. |
| industryIdFrom     | int  | The first base IMPLAN industry identifier in the mapped range. |
| industryIdTo       | int  | The last base IMPLAN industry identifier in the mapped range. |

---

# `GET /api/v1/aggregationSchemes/{aggregationSchemeId}/industry-mapping`

| Parameter           | Spec  | Type | Details                                             |
| ------------------- | ----- | ---- | --------------------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` the industry maps are for. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/aggregationSchemes/2127/industry-mapping`

#### 📥 Response

> ```json
> [
>     {
>         "displayCode": "1",
>         "displayDescription": "Threes",
>         "codeFrom": 3,
>         "codeTo": 3,
>         "industryIdFrom": 4640,
>         "industryIdTo": 4640
>     }
> ]
> ```
