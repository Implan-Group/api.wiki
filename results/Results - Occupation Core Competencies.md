# Results - Occupation Core Competencies

Exports an impact run's occupation core competencies as a ZIP file.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/18590235069339-Occupation-Results

---

# `GET /api/v1/impact/results/ImpactOccupationCoreCompetencies/{runId}`

This endpoint returns a `zip` file containing `csv` reports of the Occupation Core Competencies for a Impact Analysis.

| Parameter                  | Spec  | Type              | Details |
| -------------------------- | ----- | ----------------- | ------- |
| runId                      | route | int               | The impact analysis run identifier. |
| occupationAggregationLevel | body  | int               | The Occupation Aggregation Level, by code. United States: 1 Total, 2 Major, 3 Minor, 4 Broad, 5 Detail. Canada: 1 Broad, 2 Major, 3 SubMajor, 4 Minor, 5 UnitGroup. |
| occupationDataYear         | body  | int               | The Occupation Data Year. |
| industryCode               | body  | int❔             | An optional Industry Code. |
| occupationCode             | body  | str❔             | An optional occupation code, such as `11-1000`. |
| regions                    | body  | array[str]        | The Regions to include, such as `Oregon (2024)`. Send `[]` for all. |
| impacts                    | body  | array[str or int] | The impact types to include: `Direct`, `Indirect`, and `Induced`. Send `[]` for all. |
| groupNames                 | body  | array[str]        | The Group titles to include. Send `[]` for all. |
| eventNames                 | body  | array[str]        | The Event titles to include. Send `[]` for all. |
| eventTags                  | body  | array[str]        | The Event Tags to include. Send `[]` for all. |

> [!NOTE]
> **CANADA**: Use `/api/v1/impact/results/ImpactOccupationCoreCompetenciesCanada/{runId}`.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/results/ImpactOccupationCoreCompetencies/17289`
> ```json
> {
>     "occupationAggregationLevel": 3,
>     "occupationDataYear": 2023,
>     "industryCode": null,
>     "occupationCode": null,
>     "regions": [],
>     "impacts": [],
>     "groupNames": [],
>     "eventNames": [],
>     "eventTags": []
> }
> ```

#### 📥 Response

> - A `zip` file containing 6 files
> 	- Ability.csv
> 	- Education.csv
> 	- Knowledge.csv
> 	- OnJobTraining.csv
> 	- Skill.csv
> 	- WorkExperience.csv
