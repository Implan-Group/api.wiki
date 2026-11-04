# Customize Industry

Builds a customized Region from changed Industry data.

---

# `POST /api/v1/region/build/CustomizeIndustry/{aggregationSchemeId}`

This endpoint initiates a new model build that incorporates user provided industry customizations. It counts against the Region Models limit of 5 model builds a minute. Only the industries being customized need to be provided in the request body customization array. All fields must be provided for each customization.

| Parameter           | Spec  | Type | Details                                                        |
| ------------------- | ----- | ---- | -------------------------------------------------------------- |
| aggregationSchemeId | route | int  | The [[Aggregation Scheme Id\|Aggregation Schemes]] to filter by. |
| body                | body  | json | The customization, described in the table below. |

| Property               | Type                          | Details |
| ---------------------- | ----------------------------- | ------- |
| modelName              | str                           | The name for the customized model. |
| hashId                 | str❔                         | The HashId of the base Region. Supply exactly one of `hashId`, `urid`, or `userModelId`. |
| urid                   | int❔                         | The Urid of the base Region. Supply exactly one of `hashId`, `urid`, or `userModelId`. |
| userModelId            | int❔                         | The UserModelId of the base Region. Supply exactly one of `hashId`, `urid`, or `userModelId`. |
| customizedIndustryData | array[Industry Economic Data] | The customized data for the Industries being changed. Every field is required for each Industry. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/region/build/CustomizeIndustry/14`
>
> ```json
> {
>     "modelName": "Customized Model Name",
>     "urid": 1860086,
>     "userModelId": null,
>     "hashId": null,
>     "customizedIndustryData": [
>         {
>             "output": 880065020.8526169,
>             "employeeCompensation": 1290736.0910256733,
>             "proprietorIncome": 242123266.86085218,
>             "otherPropertyTypeIncome": 190558603.13303137,
>             "taxOnProductionAndImports": 1927449.7258658477,
>             "employment": 900,
>             "industryId": 4638
>         }
>     ]
> }
> ```

#### 📥 Response
