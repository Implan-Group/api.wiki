# Import Events

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/360040713754-Using-the-Event-Template

---

# `POST /api/v1/impact/project/import/{projectId}`

This endpoint allows you to use the [Event Template](https://support.implan.com/hc/en-us/articles/360040713754-Using-the-Event-Template) to define new [[Events]] for an existing [[Projects|Project]].

The response will be a `200 OK` if the template was processed and imported, and a `400 Bad Request` with details if validation of the template failed.

| Parameter | Spec  | Type | Details                                 |
| --------- | ----- | ---- | --------------------------------------- |
| projectId | route | guid | The [[Projects\|Project]]'s identifier. |
| body      | body  | form | The form data for an [[EventTemplate]]. |

---

## 🧾Example

#### 📤 Request

> `POST /api/v1/impact/project/import/03be9dc4-bad7-4d9c-92f9-184c4388ad56`

> ![[EventTemplate_Sample.png]]

#### 📥 Response

> `200 OK`