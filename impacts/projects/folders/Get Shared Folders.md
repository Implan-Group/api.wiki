# Get Shared Folders

---

# `GET /api/v1/impact/shared-folders`

This endpoint returns all Project Folders that have been shared with the current user.

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/impact/shared-folders`

#### 📥 Response

> ```json
> [
>     {
>         "id": "395",
>         "title": "PHX-11337 Test Config With Access Limits",
>         "created": "2024-03-28T17:13:27",
>         "ownerId": 171,
>         "parentId": null
>     },
>     {
>         "id": "432",
>         "title": "PHX-9262",
>         "created": "2024-04-26T17:13:33",
>         "ownerId": 171,
>         "parentId": null
>     }
> ]
> ```

