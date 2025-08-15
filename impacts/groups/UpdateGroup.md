# Update Group

> [!NOTE]
> You can change any detail in a [[Groups#The Group Object]].

---

# `PUT /api/v1/impact/project/{projectId}/group/{groupId}`

This endpoint modifies an existing [[Groups|Group]].

| Parameter | Spec  | Type | Details                                        |
| --------- | ----- | ---- | ---------------------------------------------- |
| projectId | route | guid | The [[Projects\|Project's]] identifier.        |
| eventId   | route | guid | The [[Events\|Event's]] identifier.            |
| body      | body  | str  | The updated [[Groups\|Group's]] specification. |

---

## 🧾Example

#### 🏛️ Original

> ```json
> {
>     "id": "1d81eeec-1ace-4fbc-a90f-1189e32e6061",
>     "projectId": "03be9dc4-bad7-4d9c-92f9-184c4388ad56",
>     "hashId": "9EbJv6yJb0",
>     "urid": 1324982,
>     "userModelId": null,
>     "modelId": 3879,
>     "title": "Example Group",
>     "dollarYear": 2021,
>     "scalingFactor": 1.0,
>     "datasetId": 83,
>     "groupEvents": [
>         {
>             "eventId": "840f5441-c747-4875-ad82-ca2977ae57c7",
>             "scalingFactor": 1.0
>         }
>     ]
> }
> ```

#### 📤 Request

> `PUT /api/v1/impact/project/03be9dc4-bad7-4d9c-92f9-184c4388ad56/group/a13f41d7-6d6f-4a99-94e7-aa38dc6d224b`

> ```json
> {
>     "title": "Example - Changed Title",
>     "dollarYear": 2023,
>     "datasetId": 87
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
>     "datasetId": 87,
>     "groupEvents": []
> }
> ```