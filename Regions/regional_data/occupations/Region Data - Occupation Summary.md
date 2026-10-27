# Region Data - Occupation Summary

Exports a Region's Occupation Summary as a CSV file.

---

## 🖽 The Export Request Object

| Property                   | Type       | Details                                          |
| -------------------------- | ---------- | ------------------------------------------------ |
| occupationAggregationLevel | str or int | The code or name of the `Aggregation Level`.     |
| occupationDataYear         | int        | The `Data Year` to be used.                      |

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionOccupationSummary`

This endpoint provides a `csv` of occupation summary as found in IMPLAN Cloud under `Regions -> Occupation Data -> Region Occupation Summary`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |
| body                | body  | str   | An `Export Request` object.                   |

> [!NOTE]<br>
> **CANADA**: Use `api/v1/regions/export/{aggregationSchemeId}/RegionOccupationSummaryCanada`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/RegionOccupationSummary?hashId=9pbP1nM0VN`

> ```json
> {
>     "occupationDataYear": 2023,
>     "occupationAggregationLevel": 3
> }
> ```

#### 📥 Response

> ```csv
> OCC Code,Occupation,Wage and Salary Employment,Wage and Salary Income,Supplements to Wages and Salaries,Employee Compensation,Hours Worked,Location Quotient
> 11-1000,Top Executives,138052.4126965608,21162264577.533184,3797754852.1712418,24960019429.704422,301251130.3054775,1.0133897372656269
> 11-2000,"Advertising, Marketing, Promotions, Public Relations, and Sales Managers",38017.35688531453,7477005313.940201,1277928087.127036,8754933401.06724,80457738.78979486,1.0199373769308784
> 11-3000,Operations Specialties Managers,87345.13351830884,16594297403.441034,3033670510.1937375,19627967913.63477,183590972.31318322,1.0140617831518526
> ...
> ```
