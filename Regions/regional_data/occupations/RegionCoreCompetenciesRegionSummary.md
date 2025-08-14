# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionCoreCompetenciesRegionSummary`

This endpoint provides a `zip` of CSV files for each table as found in IMPLAN Cloud under `Regions -> Occupation Data -> Core Competencies -> Region Summary`.

| Parameter           | Spec  | Type  | Details                                                               |
| ------------------- | ----- | ----- | --------------------------------------------------------------------- |
| aggregationSchemeId | route | int   | The [[AggregationSchemes\|Aggregation Scheme]] to filter by.          |
| hashId              | query | str❔ | The [[Glossary#HashId\|HashId]] of the Region to filter by.           |
| urid                | query | int❔ | The [[Glossary#URID\|Urid]] of the Region to filter by.               |
| userModelId         | query | int❔ | The [[Glossary#UserModelId\|UserModelId]] of the Region to filter by. |
| body                | body  | str   | Fully formed `json` for the Export Request (see below)                |

| Property                   | Type       | Details                                                   |
| -------------------------- | ---------- | --------------------------------------------------------- |
| occupationAggregationLevel | str or int | [[RegionOccupations#Occupation Aggregation Type / Level]] |
| occupationDataYear         | int        | The [[DataYears\|Data Year]] to be used.                  |

---

## Example

`GET /api/v1/regions/export/14/RegionCoreCompetenciesRegionSummary?hashId=9pbP1nM0VN`

```json
{
  "occupationAggregationLevel": 3,
  "occupationDataYear": 2023
}
```

#### Response

```
# The response is a zip file with the default name `RegionCoreCompetenciesRegionSummary.zip` that contains 6 files:
Ability.csv
Education.csv
Knowledge.csv
OnJobTraining.csv
Skill.csv
WorkExperience.csv
```