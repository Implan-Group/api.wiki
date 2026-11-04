# Region Data - Overview Industries

Exports an overview of a Region's Industries as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/RegionOverviewIndustries`

This endpoint provides a `csv` of data equivalent to the `Industries` table found in IMPLAN Cloud under `Regions -> Regions Overview`.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

> [!CAUTION]
> Exactly _one_ of `hashId`, `urid`, or `userModelId` _must_ be specified.

> [!NOTE]
> This endpoint can also be used for Canadian Regions.
> **INTL**: Use `/api/v1/regions/export/intl/{aggregationSchemeId}/RegionOverviewIndustries`. For an International Region this route returns `Average Proprietor Income per Proprietor` as zero or empty for most Industries.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/RegionOverviewIndustries?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Display Code,Display Description,Employment,Labor Income,Output,Average Employee Compensation per Wage and Salary Employee,Average Proprietor Income per Proprietor
> 1,Oilseed farming,18.0,2371463.0,11246990.0,28954.0,140075.0
> ```
