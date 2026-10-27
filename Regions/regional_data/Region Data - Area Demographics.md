# Region Data - Area Demographics

Exports a Region's demographic data, such as population, households, age, education, and employment, as a ZIP file of CSV files.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/study-area-data-area-demographics`

This endpoint provides a `zip` file containing one `csv` per table on the `Area Demographics` dashboard, found in IMPLAN Cloud under `Regions -> Study Area Data -> Area Demographics`.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| hashId              | query | str  | The `HashId` of the Region to filter by. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/study-area-data-area-demographics?hashId=RgxpAElJaK`

#### 📥 Response

> - A `zip` file containing 14 files
> 	- LandAreaAndPopulataion.csv
> 	- Households.csv
> 	- LanguageSpokenAtHome.csv
> 	- AgeAndSex.csv
> 	- RaceAndEthnicity.csv
> 	- RegionalEmployeeWageAndSalaryIncomeByPlaceOfResidence.csv
> 	- ResidentWageAndSalaryIncomeByPlaceOfWork.csv
> 	- HousingOccupancyAndVacancy.csv
> 	- LaborForceParticipationRateByRace.csv
> 	- LaborForceParticipationRateByAge.csv
> 	- UnemploymentRateByRace.csv
> 	- UnemploymentRateByAge.csv
> 	- EducationalAttainmentAges18To24.csv
> 	- EducationalAttainmentAges25AndUp.csv
>
> The file names are exactly as the API sends them, including the spelling of `LandAreaAndPopulataion.csv`. That file holds:
>
> ```csv
> Land Area,Population
> 96002.5,4272371
> ```
