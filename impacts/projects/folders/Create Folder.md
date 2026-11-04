# Create Folder

Creates a [[Project Folder|Project Folders]].

---

# `POST /api/v1/impact/folder`

The endpoint creates a new Project Folder. Folder titles must not contain any of `& | ; % * ? ! = ' " ^ #`.
Include a `parentId` in the Request Body's Folder Specification in order to nest folders.

| Parameter | Spec | Type | Details            |
| --------- | ---- | ---- | ------------------ |
| body      | body | json | A `Folder Object`. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/impact/folder`

> ```json
> {
>     "Title": "Example Folder"
> }
> ```

#### 📥 Response

> ```json
> {
>     "id": "590",
>     "title": "Example Folder",
>     "created": "2025-08-12T14:25:34",
>     "ownerId": 1378,
>     "parentId": null
> }
> ```
