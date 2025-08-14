# Industry Codes by Industry Set

---

# `GET /api/v1/IndustryCodes`

- This is the same as calling the below endpoint with `industrySetId` equal to the current default US [[GetIndustrySets|Industry Set's Id]].

---

# `GET /api/v1/IndustryCodes?industrySetId={industrySetId}`

Returns a list of all the [[Industries#🖽 The Industry Code Object|Industry Codes]] in a particular [[Industries#🖽 The Industry Set Object|Industry Set]].

| Parameter     | Type | Details                                                              |
| ------------- | ---- | -------------------------------------------------------------------- |
| industrySetId | int  | The `Industry Set` that the resulting `IndustryCode` will belong to. |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/IndustryCodes`

#### 📥 Response

> ```json
> [
>     {
>         "id": 5594,
>         "code": 1,
>         "description": "Oilseed farming"
>     },
>     {
>         "id": 5595,
>         "code": 2,
>         "description": "Grain farming"
>     },
> ]
> ```
