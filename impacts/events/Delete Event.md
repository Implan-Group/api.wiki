# Delete Event

Deletes an [[Event|Events]] from a [[Project|Projects]].

---

# `DELETE /api/v1/impact/project/{projectId}/event/{eventId}`

This endpoint deletes an existing [[Event|Events]].
The response will simply be a `200 OK` if the event has been deleted.

| Parameter | Spec  | Type | Details                   |
| --------- | ----- | ---- | ------------------------- |
| projectId | route | guid | The Project's identifier. |
| eventId   | route | guid | The Event's identifier.   |

---

## 🧾 Example

#### 📤 Request

> `DELETE /api/v1/impact/project/496256c2-a089-4d42-a1a1-cafe73a43216/event/a13f41d7-6d6f-4a99-cafe-aa38dc6d224b`

#### 📥 Response

> `200 OK`
