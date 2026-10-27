# Region Data - Occupation Averages

Exports a Region's Occupation Averages as a CSV file.

---

## 🖽 The Export Request Object

| Property                   | Type       | Details                                          |
| -------------------------- | ---------- | ------------------------------------------------ |
| occupationAggregationLevel | str or int | The code or name of the `Aggregation Level`.     |
| occupationDataYear         | int        | The `Data Year` to be used.                      |

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionOccupationAverages`

This endpoint provides a `csv` of occupation averages as found in IMPLAN Cloud under `Regions -> Occupation Data -> Region Occupation Averages`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |
| body                | body  | str   | An `Export Request` object.                   |

> [!NOTE]<br>
> **CANADA**: Use `api/v1/regions/export/{aggregationSchemeId}/RegionOccupationAveragesCanada`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/RegionOccupationAverages?hashId=9pbP1nM0VN`

> ```json
> {
>     "occupationDataYear": 2023,
>     "occupationAggregationLevel": 3
> }
> ```

#### 📥 Response

> ```csv
> OCC Code,Occupation,Average Wage and Salary Income,Average Supplements to Wages and Salaries,Average Employee Compensation,Average Hours per Year,Average Wage and Salary Income per Hour,Average Supplements to Wages and Salaries per Hour,Average Employee Compensation per Hour
> 11-1000,Top Executives,153291.52286565088,27509.514524159124,180801.03738981017,2182.1504196933292,70.24791759643858,12.60660781030173,82.8545254067404
> 11-2000,"Advertising, Marketing, Promotions, Public Relations, and Sales Managers",196673.46513582685,33614.33281598488,230287.79795181248,2116.3422547366645,92.93084079176921,15.88322150670639,108.81406229847597
> 11-3000,Operations Specialties Managers,189985.3687894645,34731.9923617476,224717.36115121312,2101.9027038833046,90.38732784275074,16.52407235481433,106.91140019756556
> ...
> ```
