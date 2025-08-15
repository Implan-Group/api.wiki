# Create Project

> [!WARNING]
> Do not specify an `id` in the Project Json, it will be automatically generated and returned.

---

# `POST /api/v1/impact/project`

This endpoint creates a new Project.

| Parameter | Spec | Type | Details                                                      |
| --------- | ---- | ---- | ------------------------------------------------------------ |
| body      | body | json | The [[Projects\|Project]] specification for the new Project. |

---

## 🧾Example

#### 📤 Request

> `POST /api/v1/impact/project`

> ```json
> {
>     "Title": "Example Project API",
>     "AggregationSchemeId": 14,
>     "HouseholdSetId": 1,
>     "IsMrio": false
> }
> ```

#### 📥 Response

> ```json
> {
> 	// This is only example data
>     "id": "496256c2-a089-4d42-a1a1-cafe73a43216",
>     "title": "Example Project API",
>     "aggregationSchemeId": 14,
>     "householdSetId": 1,
>     "isMrio": false,
>     "folderId": null,
>     "lastImpactRunId": null
> }
> ```