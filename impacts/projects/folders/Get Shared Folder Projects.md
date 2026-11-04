# Get Shared Folder Projects

Returns the [[Projects]] in a [[Project Folder|Project Folders]] shared with the authenticated user.

---

# `GET /api/v1/impact/shared-folders/{id}/projects`

This endpoint returns a list of all [[Projects]] assigned to a particular Folder that has been shared with the current user.

| Parameter | Spec  | Type | Details                  |
| --------- | ----- | ---- | ------------------------ |
| id        | route | str  | The shared Folder's identifier. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/shared-folders/432/projects`

#### 📥 Response

> ```json
> [
>     {
>         "id": "5c3f483e-03f0-11ef-b006-1266878a14f1",
>         "title": "Template Import Example",
>         "aggregationSchemeId": 8,
>         "householdSetId": 1,
>         "isMrio": false,
>         "folderId": null,
>         "lastImpactRunId": null
>     }
> ]
> ```
