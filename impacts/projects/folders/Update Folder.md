# Update Folder

Updates a [[Project Folder|Project Folders]].

---

# `PUT /api/v1/impact/folder/{id}`

The endpoint updates an existing Project Folder.

| Parameter | Spec  | Type | Details                  |
| --------- | ----- | ---- | ------------------------ |
| id        | route | str  | The identifier of the Folder to update. |
| body      | body  | json | A `Folder Object`.       |

> [!WARNING]
> Send the Folder's identifier both as `id` in the route and as the `id` property in the body.

---

## 🧾 Example

#### 🏛️ Original

> ```json
> {
>     "id": "591",
>     "title": "Example Folder - Nested",
>     "created": "2025-08-12T14:39:54",
>     "ownerId": 1378,
>     "parentId": null
> }
> ```

#### 📤 Request

> `PUT /api/v1/impact/folder/591`

> ```json
> {
>     "id": "591",
>     "Title": "Updated Folder Title",
>     "ParentId": 590
> }
> ```

#### 📥 Response

> ```json
> {
>     "id": "591",
>     "title": "Updated Folder Title",
>     "created": "2025-08-12T14:39:54",
>     "ownerId": 1378,
>     "parentId": 590
> }
> ```
