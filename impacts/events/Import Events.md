# Import Events

Adds [[Events]] to a [[Project|Projects]] in bulk by uploading a filled Event Template.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/360040713754-Using-the-Event-Template

---

# `POST /api/v1/impact/project/import/{projectId}`

This endpoint allows you to use the [Event Template](https://support.implan.com/hc/en-us/articles/360040713754-Using-the-Event-Template) to define new [[Events]] for an existing Project.

The response will be a `200 OK` if the template was processed and imported, and a `400 Bad Request` with details if validation of the template failed.

#### Blank Templates
Fill the blank template for the Project's Industry Set; a template for a different set is rejected.
- [US 528](https://support.implan.com/hc/article_attachments/31846310653723)
- [US 546](https://support.implan.com/hc/article_attachments/28726382924059)
- [Canada 235](https://support.implan.com/hc/article_attachments/34805745157147)
- [Canada 236](https://support.implan.com/hc/article_attachments/49510601287323)
- [International](https://support.implan.com/hc/article_attachments/28726664391451)

#### Template Rules
- Each event type has its own sheet. Keep the formats the blank template shows: a `100%` cell means 100%, not 100.
- Give every event a value, and leave no formulas in the cells.
- A row left on any sheet is imported as an event. The US 528 blank has shipped with a test row on its Industry Spending Pattern sheet; delete it.
- Groups are optional. On the Groups sheet a state's FIPS code is five digits, such as `41000` for Oregon, and a county's is five digits, such as `41019`. If you fill the Groups sheet, fill the Group Events sheet too: the import does not assign Events to Groups on its own, and a Group with no Events cannot be run.
- Keep one upload to about 500 Events.
- A rejected template answers `400 Bad Request`, and the details name what to fix.

A walkthrough that uploads a template from C#, Python, or R is in [ImportEvents.md](https://github.com/Implan-Group/api/blob/main/impact/workflows/ImportEvents.md).

| Parameter | Spec  | Type | Details                              |
| --------- | ----- | ---- | ------------------------------------ |
| projectId | route | guid | The Project's identifier.            |
| excelFile | form  | file | The filled Event Template, sent as `multipart/form-data` in a field named `excelFile`. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/impact/project/import/03be9dc4-bad7-4d9c-92f9-184c4388ad56`

> !![A filled Event Template](images/EventTemplate_Sample.png)

#### 📥 Response

> `200 OK`
