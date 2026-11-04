# Results - Totals

This endpoint provides final result totals for an Impact, as Direct, Indirect, and Induced estimates for several outputs.

---

## 🖽 The Result Object

| Property                       | Type  | Details |
| ------------------------------ | ----- | ------- |
| runId                          | int   | The identifier of the impact run these results belong to. |
| regionName                     | str   | The name of the Region the results are reported for. |
| dataYear                       | int   | The Data Year of the IMPLAN Dataset used for the run. |
| impactType                     | str   | The impact type the row represents: `Direct`, `Indirect`, or `Induced`. |
| impactTypeId                   | int   | The numeric identifier of the impact type. |
| output                         | float | Total Output: the value of production. |
| employment                     | float | Total employment, in jobs: an annual average of full-time and part-time jobs. |
| wagesalaryemployment           | float | Wage and salary employment, in jobs. |
| proprietoremployment           | float | Proprietor (self-employed) Employment. |
| laborIncome                    | float | Total labor income: employee compensation plus proprietor income. |
| employeeCompensation           | float | Employee compensation: wages, salaries, and benefits. |
| proprietorIncome               | float | Proprietor income: the income of self-employed workers. |
| otherPropertyTypeIncome        | float | Other property type income: corporate profits, rents, dividends, and interest. |
| taxOnProductionAndImports      | float | Taxes on production and imports, less subsidies. |
| subCountyGeneralTaxes          | float | Sub-county general government tax revenue. |
| subCountySpecialDistrictsTaxes | float | Sub-county special district tax revenue. |
| countyTaxes                    | float | County tax revenue. |
| stateTaxes                     | float | State tax revenue. |
| federalTaxes                   | float | Federal tax revenue. |
| totalTaxes                     | float | Total tax revenue across all levels of government. |

---

# `GET /api/v1/impact/results/{runId}`

| Parameter  | Spec  | Type  | Details                                                            |
| ---------- | ----- | ----- | ------------------------------------------------------------------ |
| runId      | route | int   | The analysis run identifier.                                       |
| dollarYear | query | int❔ | An optional override for the `Dollar Year` the results will be in. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/17280`

#### 📥 Response

> ```json
> [
>     {
>         "runId": 17280,
>         "regionName": "Group 5",
>         "dataYear": "2020",
>         "impactType": "Direct",
>         "impactTypeId": 1,
>         "output": 20283674846.79369,
>         "employment": 80396.98835537401,
>         "wagesalaryemployment": 57850.62132952054,
>         "proprietoremployment": 22546.367025853488,
>         "laborIncome": 24430071828.524586,
>         "employeeCompensation": 4426187312.784757,
>         "proprietorIncome": 20003884515.73983,
>         "otherPropertyTypeIncome": 237643298.92504603,
>         "taxOnProductionAndImports": 408366365.5705692,
>         "subCountyGeneralTaxes": 23957.262679038602,
>         "subCountySpecialDistrictsTaxes": 2.122569325080405,
>         "countyTaxes": 241321.39988444754,
>         "stateTaxes": 305684.8348221214,
>         "federalTaxes": 3577768.462463037,
>         "totalTaxes": 4148734.0824179705
>     }
> ]
> ```
