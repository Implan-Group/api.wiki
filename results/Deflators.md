# Deflators

Returns the deflator factors that convert results between Dollar Years.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/29667978712859-Deflators

---

## 🖽 The Deflator Object

| Property    | Type  | Details |
| ----------- | ----- | ------- |
| dollar_year | int   | The Dollar Year the deflator factor applies to. |
| code        | int   | The industry or commodity code the factor applies to (its meaning follows the requested deflator type). |
| value       | float | The deflator factor to multiply values by. |
| description | str   | The name of the Industry or Commodity that `code` identifies. |

---

## 📋 Deflator Types

| Code | Name             | Details |
| ---- | ---------------- | ------- |
| 1    | Industry         | Deflators for Industries, by Industry code. |
| 2    | Commodity        | Deflators for Commodities, by Commodity code. |
| 4    | OtherInstitution | Deflators for other institutions. |
| 7    | Household        | Deflators for households. |
| 8    | TradeInstitution | Deflators for trade institutions. |
| 9    | ValueAddedFactor | Deflators for value added factors. |

---

# `GET /api/v1/deflators/{aggregationSchemeId}/{datasetId}/{deflatorTypeCode}`

This endpoint provides a list of possible Dollar Year Deflators that can be applied to other results.

| Parameter           | Spec  | Type | Details                                |
| ------------------- | ----- | ---- | -------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by. |
| datasetId           | route | int  | The `Dataset` to filter by.            |
| deflatorTypeCode    | route | int  | The Code for the `Deflator Type`.      |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/deflators/14/119/1`

#### 📥 Response

> ```json
> [
>     {
>         "dollar_year": 1997,
>         "code": 1,
>         "value": 0.910752133185447,
>         "description": "Oilseed farming"
>     },
>     {
>         "dollar_year": 1997,
>         "code": 2,
>         "value": 0.749072436159115,
>         "description": "Grain farming"
>     }
> ]
> ```
