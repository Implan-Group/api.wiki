# Page Name

What the endpoint does, and when to use it.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/0000000000

> [!NOTE]
> A page-level note, if one is needed.

---

## 🖽 The X Object

| Property | Type | Details |
| -------- | ---- | ------- |
| id       | int  | The X's identifier. |

---

## 📋 X Options

| Code | Name | Details |
| ---- | ---- | ------- |
| 1    | Name | What this option means. |

---

# `POST /api/v1/path-to-endpoint/{param}`

What this endpoint does, including the behaviors a caller needs: statuses beyond `200 OK`, polling, and limits.

| Parameter | Spec  | Type | Details |
| --------- | ----- | ---- | ------- |
| param     | route | int  | The identifier of the thing being changed. |
| body      | body  | json | An `X Object`. |

> [!WARNING]
> An endpoint-specific warning, if one is needed.

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/path-to-endpoint/147`

> ```json
> {
>     "name": "Example"
> }
> ```

#### 📥 Response

> ```json
> {
>     "id": 147,
>     "name": "Example"
> }
> ```
