# Delete Folder

Deletes a [[Project Folder|Project Folders]].

---

## 📋 Project Handling Type

| Code | Name       | Details                                                           |
| ---- | ---------- | ----------------------------------------------------------------- |
| 0    | Delete     | Delete all the Projects in the folder.                            |
| 1    | MoveToRoot | Moves any Projects from the folder into its Parent (or the root). |

---

# `DELETE /api/v1/impact/folder/{id}`

This endpoints deletes an existing Project Folder.
The response will be `200 OK` when the folder has been deleted.

| Parameter           | Spec  | Type  | Details                                                                                              |
| ------------------- | ----- | ----- | ---------------------------------------------------------------------------------------------------- |
| id        | route | str  | The identifier of the Folder to delete. |
| projectHandlingType | query | str❔ | What to do with the Projects in the folder and the folders inside it: `Delete` or `MoveToRoot`. Required when any of them hold a Project; without it the request answers `400 Bad Request` and nothing is deleted. |

---

## 🧾 Example

#### 📤 Request

> `DELETE /api/v1/impact/folder/591?projectHandlingType=Delete`

#### 📥 Response

> `200 OK`
