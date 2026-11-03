# Region Data - Environmental Details

Exports a Region's environmental detail as a CSV file.

> [!NOTE]
> Unlike many other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified for any of these endpoints. Failure to specify exactly one of those values will result in an error.

---

## 🖽 The Export Request Object

| Property                     | Type         | Details                                                                                      |
|------------------------------|--------------|----------------------------------------------------------------------------------------------|
| environmentReleaseString     | str          | The year to filter environmental release data by.                                            |
| industryCodes                | array[int]❔ | An array of [[Industry Data]] used to filter the data.                                       |
| environmentCategory          | str          | The category of environmental effects to filter by.                                          |
| environmentalDataSpecificity | str          | The environmental data specificity (`National` or `Subnational`). `National` is the default. |

See the comment on the Region Data - Environmental page for more regarding Environmental Data Specificity.
- [[Region Data - Environmental]]
---

## 📋 Environment Categories

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/20259830843163-Using-Environmental-Data
- https://support.implan.com/hc/en-us/articles/20259678008347-2023-Environmental-Release-Notes

Please note that the valid categories depend on the `environmentReleaseString`, as different years provide different data (see the linked articles).

| Category                                                         |
| ---------------------------------------------------------------- |
| Water Withdrawals                                                |
| Point Source Releases to Water                                   |
| Greenhouse Gases                                                 |
| Mineral Extraction                                               |
| Point Source Release to Ground                                   |
| Disposals                                                        |
| Transfers                                                        |
| Air Releases                                                     |
| Criteria and Hazardous Air Emissions                             |
| Commercial Non-Hazardous Waste Excluding Construction Activities |
| Nitrogen and PHosphorous Release from Agriculture                |
| Pesticide Releases                                               |
| Commercial Non-Hazardous Waste From Construction Activities      |
| Commercial RCRA Defined Hazardous Waste                          |
| Land Use                                                         |

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/EnvironmentDetail`

This endpoint provides a CSV file containing environmental data as found in IMPLAN Cloud under `Regions -> Environmental -> Region Environmental Details`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |
| body                | body  | str   | An `Export Request` object.                   |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/EnvironmentDetail?hashId=Rgxp47ZPxK`

> ```json
> {
>     "environmentReleaseString": "2024",
>     "industryCodes": [
>         1,
>         2,
>         3
>     ],
>     "environmentCategory": "Greenhouse Gases",
>     "environmentalDataSpecificity": "National"
> }
> ```

#### 📥 Response

> ```csv
> Environment Name,Environment Context,Environment Unit,Units per $ of Output,Environmental Output
> Carbon dioxide,emission/air,kg,0.0,105201287.0
> Nitrous oxide,emission/air,kg,0.0,3315740.0
> Methane,emission/air,kg,0.0,2202353.0
> Total,,,0.0,110719381.0
> ```
