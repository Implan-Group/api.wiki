# Create Project

Creates a new [[Project|Projects]].

> [!WARNING]
> Do not specify an `id` in the Project Json, it will be automatically generated and returned.

---

# `POST /api/v1/impact/project`

This endpoint creates a new Project. Project titles must be unique among your Projects and must not contain any of `& | ; % * ? ! = ' " ^ #`. A Project's Aggregation Scheme and Household Set are fixed once it is created, and neither has a default: send both. A request without `aggregationSchemeId` answers `403 Forbidden`, naming Aggregation Scheme #0.

| Parameter | Spec | Type | Details                                                    |
| --------- | ---- | ---- | ---------------------------------------------------------- |
| body      | body | json | The [[Project\|Projects]] specification for the new Project. |

---

## 🧾 Example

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
>     "id": "496256c2-a089-4d42-a1a1-cafe73a43216",
>     "title": "Example Project API",
>     "aggregationSchemeId": 14,
>     "householdSetId": 1,
>     "isMrio": false,
>     "folderId": null,
>     "lastImpactRunId": null
> }
> ```
