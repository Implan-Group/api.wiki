# Groups

#### 🔗Links
- https://support.implan.com/hc/en-us/articles/360042981553-Groups

> [!WARNING]
> While specifying a Group to be added:
> - Do not specify an `id`, it will automatically be generated.
> - Include only _one_ of `HashId`, `Urid`, `UserModelId`, or `ModelId`.

---

## The Group Object

| Property      | Type    | Details                                                                 |
| ------------- | ------- | ----------------------------------------------------------------------- |
| id            | guid    | The group's identifier.                                                 |
| projectId     | guid    | The project's identifier.                                               |
| hashId        | str     | The [[Glossary#HashId]] for the group's [[Regions\|Region]].            |
| urid          | int❔   | The [[Glossary#URID]] for the group's Region.                           |
| userModelId   | int❔   | The [[Glossary#UserModelId]] for the group's Region.                    |
| modelId       | int❔   | The [[Glossary#ModelId]] for the group's Region.                        |
| title         | str     | A title/description for the group.                                      |
| dollarYear    | int❔   | The [[Glossary#Dollar Year]] for the group.                             |
| scalingFactor | float❔ | The [[Glossary#Scaling Factor]] for the group. (defaults to 1.0 = 100%) |
| datasetId     | int❔   | The `Dataset` for the group.                                            |
| groupEvents   | array   | A list of `Group Event` objects.                                        |

---

## The Group Event Object

| Property      | Type    | Details                                                                 |
| ------------- | ------- | ----------------------------------------------------------------------- |
| eventId       | guid    | An existing [[Events]] identifier.                                      |
| scalingFactor | float❔ | The [[Glossary#Scaling Factor]] for the group. (defaults to 1.0 = 100%) |

---

## 🌐 Endpoints

- [[Create Group]]
- [[Get Group]]
- [[Update Group]]
- [[Delete Group]]