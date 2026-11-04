# Get Shared Nested Folders

Returns the folders nested under a [[Project Folder|Project Folders]] shared with the authenticated user.

---

# `GET /api/v1/impact/shared-folders/{id}/folders`

This endpoint returns all the Folders nested under a Folder that has been shared with the current user.

| Parameter | Spec  | Type | Details                         |
| --------- | ----- | ---- | ------------------------------- |
| id        | route | str  | The shared parent Folder's identifier. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/shared-folders/391/folders`

#### 📥 Response

> ```json
> [
>     {
>         "id": "777",
>         "title": "Shared Nested Nested",
>         "created": "2025-08-12T14:40:03",
>         "ownerId": 1000,
>         "parentId": 390
>     }
> ]
> ```
