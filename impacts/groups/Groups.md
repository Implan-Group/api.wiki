# Groups

A Group places [[Events]] in a [[Region|Regions]] and a Dollar Year within a [[Project|Projects]].

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/360042981553-Groups

> [!WARNING]
> While specifying a Group to be added:
> - Do not specify an `id`, it will automatically be generated.
> - Include only _one_ of `HashId`, `Urid`, `UserModelId`, or `ModelId`.

---

## 🖽 The Group Object

| Property      | Type    | Details                                                      |
| ------------- | ------- | ------------------------------------------------------------ |
| id            | guid    | The group's identifier.                                      |
| projectId     | guid    | The project's identifier.                                    |
| hashId        | str     | The `HashId` for the group's Region.                         |
| urid          | int❔   | The `Urid` for the group's Region.                           |
| userModelId   | int❔   | The `UserModelId` for the group's Region.                    |
| modelId       | int❔   | The `ModelId` for the group's Region.                        |
| title         | str     | A title/description for the group.                           |
| dollarYear    | int     | Required. The `Dollar Year` for the group. There is no default: a Group saved without one produces an impact run that never attaches, and its status stays `404`. |
| scalingFactor | float❔ | The `Scaling Factor` for the group. (defaults to 1.0 = 100%) |
| datasetId     | int❔   | The `Dataset` for the group.                                 |
| groupEvents   | array[Group Event] | A list of `Group Event` objects.                             |

---

## 🖽 The Group Event Object

| Property      | Type    | Details                                                      |
| ------------- | ------- | ------------------------------------------------------------ |
| eventId       | guid    | An existing Event's identifier.                              |
| scalingFactor | float❔ | The `Scaling Factor` for the group. (defaults to 1.0 = 100%) |

---

## 🌐 Endpoints

- [[Create Group]]
- [[Get Group]]
- [[Update Group]]
- [[Delete Group]]
