# Run Impact Analysis

Starts an impact analysis run for a [[Project|Projects]] and returns the run's identifier.

---

# `POST /api/v1/impact/{projectId}`

This endpoint starts an Impact Analysis for a Project.

If there are any issues with the Project (missing Events, invalid Groups, etc.), a `400 Bad Request` or `500 Internal Server Error` will be the response, alongside details about the problem(s).

When the analysis is successfully started, the response will be an `int` `Impact Run Id`, which will be needed to poll for the impact's status.

| Parameter | Spec  | Type | Details                   |
| --------- | ----- | ---- | ------------------------- |
| projectId | route | guid | The Project's identifier. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/impact/8e20454a-d7c1-4521-ad53-1624dcef974a`

#### 📥 Response

> `17280`
