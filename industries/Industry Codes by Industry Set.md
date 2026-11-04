# Industry Codes by Industry Set

Returns the [[Industry Codes|Industries]] in an Industry Set.

---

# `GET /api/v1/IndustryCodes`

- This is the same as calling the below endpoint with `industrySetId` equal to the current default US Industry Set.

---

# `GET /api/v1/IndustryCodes?industrySetId={industrySetId}`

Returns a list of all the `Industry Codes` in a particular `Industry Set`. This is the only Industry Codes endpoint that reads `industrySetId`. Codes differ between Industry Sets, so a code from one set is a different industry in another.

| Parameter     | Spec  | Type | Details |
| ------------- | ----- | ---- | ------- |
| industrySetId | query | int❔ | The Industry Set's identifier. Omit it for the current default United States set. |

---

## 🧾 Example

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
>     }
> ]
> ```
