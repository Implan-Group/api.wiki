# Get Nested Folders

Returns the folders nested directly under a [[Project Folder|Project Folders]].

---

# `GET /api/v1/impact/folder/{id}/folders`

This endpoint returns all the Folders nested under a Folder.

| Parameter | Spec  | Type | Details                         |
| --------- | ----- | ---- | ------------------------------- |
| id        | route | str  | The parent Folder's identifier. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/folder/590/folders`

#### 📥 Response

> ```json
> [
>     {
>         "id": "592",
>         "title": "Example Folder - Nested II",
>         "created": "2025-08-12T14:40:59",
>         "ownerId": 1000,
>         "parentId": 590
>     }
> ]
> ```
