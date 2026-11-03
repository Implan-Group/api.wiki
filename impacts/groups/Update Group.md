# Update Group

Updates a [[Group|Groups]] in a [[Project|Projects]].

> [!NOTE]
> You can change any detail in a [[Group|Groups#-the-group-object]].

---

# `PUT /api/v1/impact/project/{projectId}/group/{groupId}`

This endpoint modifies an existing [[Group|Groups]].

| Parameter | Spec  | Type | Details                     |
| --------- | ----- | ---- | --------------------------- |
| projectId | route | guid | The Project's identifier.   |
| groupId   | route | guid | The Group's identifier.     |
| body      | body  | str  | The updated `Group Object`. |

---

## 🧾 Example

#### 🏛️ Original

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

#### 📤 Request

> `PUT /api/v1/impact/project/03be9dc4-bad7-4d9c-92f9-184c4388ad56/group/1d81eeec-1ace-4fbc-a90f-1189e32e6061`

> ```json
> {
>     "title": "Example - Changed Title",
>     "dollarYear": 2023,
>     "datasetId": 124
> }
> ```

#### 📥 Response

> ```json
> {
>     "id": "1d81eeec-1ace-4fbc-a90f-1189e32e6061",
>     "projectId": "03be9dc4-bad7-4d9c-92f9-184c4388ad56",
>     "hashId": null,
>     "urid": null,
>     "userModelId": null,
>     "modelId": null,
>     "title": "Example - Changed Title",
>     "dollarYear": 2023,
>     "scalingFactor": 1.0,
>     "datasetId": 124,
>     "groupEvents": []
> }
> ```
