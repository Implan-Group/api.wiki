# `GET /api/v1/impact/shared-folders/{folderId}/folders`

This endpoint returns all the Folders nested under a Folder that has been shared with the current user.

| Parameter | Spec  | Type | Details                         |
| --------- | ----- | ---- | ------------------------------- |
| folderId  | route | int  | The parent folder's identifier. |

---

## Example

### `GET /api/v1/impact/shared-folders/391/folders`

```json
// This is just a portion of example data
[
    {
        "id": "777",
        "title": "Shared Nested Nested",
        "created": "2025-08-12T14:40:03",
        "ownerId": 1000,
        "parentId": 390
    }
]
```

