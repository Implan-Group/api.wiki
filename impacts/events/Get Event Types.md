# Get Event Types

Returns the [[Event Types]] a particular [[Project|Projects]] accepts.

- [[Event Types]]

---

# `GET /api/v1/impact/project/{projectId}/eventtype`

This endpoint retrieves all the valid [[Event Types]] that can be used with a specific Project. The answer depends on the Project's Aggregation Scheme, so ask rather than assume.

| Parameter | Spec  | Type | Details           |
| --------- | ----- | ---- | ----------------- |
| projectId | route | guid | The Project's Id. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/project/f6ed2521-b002-4bc6-cafe-44a64868b389/eventtype`

#### 📥 Response

> ```json
> [
>     "IndustryOutput",
>     "IndustryEmployment",
>     "IndustryEmployeeCompensation",
>     "IndustryProprietorIncome",
>     "IndustryImpactAnalysis",
>     "IndustryContributionAnalysis",
>     "CommodityOutput",
>     "LaborIncome",
>     "HouseholdIncome",
>     "IndustrySpendingPattern",
>     "InstitutionalSpendingPattern",
>     "CustomSpendingPattern",
>     "CustomIndustryImpactAnalysis"
> ]
> ```
