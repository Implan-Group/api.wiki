# `GET /api/v1/impact/results/ImpactOccupationCoreCompetencies/{runId}`

This endpoint returns a `zip` of `csv` reports of the Occupation Core Competencies for a Impact Analysis.

https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

| Parameter | Spec  | Type              | Details                                                                |
| --------- | ----- | ----------------- | ---------------------------------------------------------------------- |
| runId     | route | int               | The [[RunImpact\|Impact Run Identifier]].                              |
| year      | query | int               | An optional override for the [[Glossary#Dollar Year]].                 |
| regions   | query | array[str]        |                                                                        |
| impacts   | query | array[str or int] | An optional list of [[ImpactType\|Impact Types]] to limit the results. |
| groups    | query | array[str]        |                                                                        |
| events    | query | array[str]        |                                                                        |
| eventTags | query | array[str]        | An optional list of Event Tags to limit the results.                   |

---

## Example

### `GET /api/v1/impact/results/ImpactOccupationCoreCompetencies/17289`

#### Response

A `zip` file containing 6 files:
- Ability.csv
- Education.csv
- Knowledge.csv
- OnJobTraining.csv
- Skill.csv
- WorkExperience.csv