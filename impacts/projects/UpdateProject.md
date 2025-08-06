# `PUT /api/v1/impact/project/{projectId}`

This endpoint modifies an existing Project.

> [!WARNING]
> You cannot change a Project's [[AggregationSchemes|Aggregation Scheme]] nor [[HouseholdSets|Household Set]] as that could potentially invalidate existing Events and/or Groups.

| Parameter | Spec  | Type | Details                                                          |
| --------- | ----- | ---- | ---------------------------------------------------------------- |
| projectId | route | guid | The Project's Id.                                                |
| body      | body  | json | The [[Projects\|Project]] specification to apply to the Project. |

---

## Example

 `PUT /api/v1/impact/project/496256c2-a089-4d42-a1a1-cafee3a43216`

```json
{
    "Title": "New Title",
    "IsMrio": true
}
```

#### Response

```json
// This is only example data
{
    "id": "496256c2-a089-4d42-a1a1-cafe73a43216",
    "title": "New Title",
    "aggregationSchemeId": 14,
    "householdSetId": 1,
    "isMrio": true,
    "folderId": null,
    "lastImpactRunId": null
}
```