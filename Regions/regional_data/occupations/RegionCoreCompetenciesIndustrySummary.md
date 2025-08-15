# Region Core Competencies - Industry Summary

---

## 🖽 The Export Request Object

| Property                   | Type       | Details                                                   |
| -------------------------- | ---------- | --------------------------------------------------------- |
| occupationAggregationLevel | str or int | [[RegionOccupations#Occupation Aggregation Type / Level]] |
| occupationDataYear         | int        | The [[DataYears\|Data Year]] to be used.                  |
| industryCode               | int        | The [[IndustryCodes\|Industry Code]] for the industry.    |

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionCoreCompetenciesIndustrySummary`

This endpoint provides a `zip` of CSV files for each table as found in IMPLAN Cloud under `Regions -> Occupation Data -> Core Competencies -> Industry Summary`.

The response will be a `zip` file containing 6 `csvs`:
- Ability - Industry Code #.csv
- Education - Industry Code #.csv
- Knowledge - Industry Code #.csv
- OnJobTraining - Industry Code #.csv
- Skill - Industry Code #.csv
- WorkExperience - Industry Code #.csv

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |
| body                | body  | str   | An `Export Request` object.                                           |

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/regions/export/14/RegionCoreCompetenciesIndustrySummary?hashId=9pbP1nM0VN`

> ```json
> {
>   "occupationAggregationLevel": 3,
>   "occupationDataYear": 2023,
>   "industryCode": 1
> }
> ```

#### 📥 Response

```
# The response is a zip file with the default name `RegionCoreCompetenciesIndustrySummary-IndustryCode-#.zip` that contains 6 files.
```