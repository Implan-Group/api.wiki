# `GET /api/v1/impact/project/{projectId}/event/{eventId}`

This endpoint retrieves the specification for an existing [[Events|Event]].

| Parameter | Spec  | Type | Details                   |
| --------- | ----- | ---- | ------------------------- |
| projectId | route | guid | The Project's identifier. |
| eventId   | route | guid | The Event's identifier.   |

---

## Example

### `GET /api/v1/impact/project/03be9dc4-bad7-4d9c-cafe-184c4388ad56/event/a13f41d7-6d6f-4a99-cafe-aa38dc6d224b`

```json
{
    "output": 147000.13,
    "employment": 20.25,
    "employeeCompensation": 50000.23,
    "proprietorIncome": 3400.0,
    "industryCode": 0,
    "marginType": "ProducerPrice",
    "percentage": null,
    "datasetId": null,
    "id": "a13f41d7-6d6f-4a99-cafe-aa38dc6d224b",
    "projectId": "03be9dc4-bad7-4d9c-cafe-184c4388ad56",
    "impactEventType": "IndustryOutput",
    "title": "Example Industry Output Event",
    "tags": [
        "test"
    ]
}
```
