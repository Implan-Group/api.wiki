# Get Shared Folders

Returns the [[Project Folders]] other users have shared with the authenticated user.

---

# `GET /api/v1/impact/shared-folders`

This endpoint returns all Project Folders that have been shared with the current user.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/shared-folders`

#### 📥 Response

> ```json
> [
>     {
>         "id": "395",
>         "title": "Shared Folder With Access Limits",
>         "created": "2024-03-28T17:13:27",
>         "ownerId": 171,
>         "parentId": null
>     },
>     {
>         "id": "432",
>         "title": "Shared Templates",
>         "created": "2024-04-26T17:13:33",
>         "ownerId": 171,
>         "parentId": null
>     }
> ]
> ```
