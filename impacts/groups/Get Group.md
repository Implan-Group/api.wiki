# Get Group

Returns a single [[Group|Groups]] from a [[Project|Projects]].

---

# `GET /api/v1/impact/project/{projectId}/group/{groupId}`

This endpoint retrieves an existing Group. Read a single Group this way, rather than scanning the list, when you care about a Group's settings such as its scaling factors; the single-Group read is the authoritative one.

| Parameter | Spec  | Type | Details                   |
| --------- | ----- | ---- | ------------------------- |
| projectId | route | guid | The Project's identifier. |
| groupId   | route | guid | The Group's identifier.   |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/project/03be9dc4-bad7-4d9c-92f9-184c4388ad56/group/1d81eeec-1ace-4fbc-a90f-1189e32e6061`

#### 📥 Response

> ```json
> {
>     "id": "1d81eeec-1ace-4fbc-a90f-1189e32e6061",
>     "projectId": "03be9dc4-bad7-4d9c-92f9-184c4388ad56",
>     "hashId": "Rgxp47ZPxK",
>     "urid": 1860086,
>     "userModelId": null,
>     "modelId": 306900,
>     "title": "Example Group",
>     "dollarYear": 2021,
>     "scalingFactor": 1.0,
>     "datasetId": 124,
>     "groupEvents": [
>         {
>             "eventId": "840f5441-c747-4875-ad82-ca2977ae57c7",
>             "scalingFactor": 1.0
>         }
>     ]
> }
> ```
