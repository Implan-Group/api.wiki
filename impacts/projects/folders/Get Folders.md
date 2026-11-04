# Get Folders

Returns every [[Project Folder|Project Folders]] the authenticated user owns.

---

# `GET /api/v1/impact/folder`

This endpoint returns all Project Folders that the current user Owns.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/folder`

#### 📥 Response

> ```json
> [
>     {
>         "id": "534",
>         "title": "ProjectConfigImports",
>         "created": "2025-03-06T16:37:53",
>         "ownerId": 1000,
>         "parentId": null
>     },
>     {
>         "id": "589",
>         "title": "Your Folder Title Here",
>         "created": "2025-08-12T14:19:51",
>         "ownerId": 1000,
>         "parentId": null
>     }
> ]
> ```
