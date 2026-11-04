# Transfer Project

Transfers ownership of a [[Project|Projects]] to another user.

---

# `PATCH /api/v1/impact/project/{projectId}/transfer`

This endpoint transfers ownership of a Project to another user.
The response will simply be a `200 OK` if the transfer completes.

| Parameter | Spec  | Type | Details                                                              |
| --------- | ----- | ---- | -------------------------------------------------------------------- |
| projectId | route | guid | The Project to share's Id.                                           |
| body      | body  | str  | The email address of the person you want to transfer the Project to. |

---

## 🧾 Example

#### 📤 Request

> `PATCH /api/v1/impact/project/496256c2-a089-4d42-a1a1-cafee3a43216/transfer`

> ```json
> {
>     "Email": "baz@example.com"
> }
> ```

#### 📥 Response

> `200 OK`
