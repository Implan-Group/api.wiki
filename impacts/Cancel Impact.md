# Cancel Impact

Cancels an impact analysis run that has not finished.

---

# `PUT /api/v1/impact/cancel/{runId}`

This endpoint cancels a running or completed Impact.
When the impact is cancelled, the response will be `Analysis run cancelled.`

| Parameter | Spec  | Type | Details                    |
| --------- | ----- | ---- | -------------------------- |
| runId     | route | int  | The Impact Run Identifier. |

---

## 🧾 Example

#### 📤 Request

> `PUT /api/v1/impact/cancel/17280`

#### 📥 Response

> ```
> Analysis run cancelled.
> ```
