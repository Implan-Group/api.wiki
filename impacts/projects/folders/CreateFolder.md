# `POST /api/v1/impact/folder`

The endpoint creates a new Project Folder.
Include a `parentId` in the Request Body's Folder Specification in order to nest folders.

| Parameter | Spec | Type | Details                                                |
| --------- | ---- | ---- | ------------------------------------------------------ |
| body      | body | json | The Folder's [[Folders#Specification\|specification]]. |

---

## Example

### `POST /api/v1/impact/folder`

```json
{
    "Title": "Example Folder"
}
```

#### Response

```json
// This is just a portion of example data
{
    "id": "590",
    "title": "Example Folder",
    "created": "2025-08-12T14:25:34",
    "ownerId": 1378,
    "parentId": null
}
```

