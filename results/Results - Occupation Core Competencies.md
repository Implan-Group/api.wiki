# Results - Occupation Core Competencies

Exports an impact run's occupation core competencies as a ZIP file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

---

# `GET /api/v1/impact/results/ImpactOccupationCoreCompetencies/{runId}`

This endpoint returns a `zip` file containing `csv` reports of the Occupation Core Competencies for a Impact Analysis.

| Parameter | Spec  | Type              | Details                                                  |
| --------- | ----- | ----------------- | -------------------------------------------------------- |
| runId     | route | int               | The impact analysis run identifier.                      |
| year      | query | int               | An optional override for the `Dollar Year`.              |
| regions   | query | array[str]        | An optional list of Regions to include. |
| impacts   | query | array[str or int] | An optional list of impact types to include: `Direct`, `Indirect`, and `Induced`. |
| groups    | query | array[str]        | The custom sector groupings. Industry codes that are not assigned to a group are added to the scheme unaggregated, exactly as in IMPLAN Cloud. |
| events    | query | array[str]        | An optional list of Event titles to include. |
| eventTags | query | array[str]        | An optional list of Event Tags to limit the results.     |

> [!NOTE]<br>
> **CANADA**: Use `/api/v1/impact/results/ImpactOccupationCoreCompetenciesCanada/{runId}`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/ImpactOccupationCoreCompetencies/17289`

#### 📥 Response

> - A `zip` file containing 6 files
> 	- Ability.csv
> 	- Education.csv
> 	- Knowledge.csv
> 	- OnJobTraining.csv
> 	- Skill.csv
> 	- WorkExperience.csv
