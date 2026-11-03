# Region Data - Industry Averages

Exports a Region's per-worker averages for each Industry, such as Output per Worker and Labor Income per Worker, as a CSV file.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/industry-averages`

This endpoint provides a `csv` of data equivalent to the `Region Industry Averages` table found in IMPLAN Cloud under `Regions -> Study Area Data -> Industry Averages`. It is for United States Regions; Canadian and International Regions have their own routes, below, because their columns differ.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| hashId              | query | str  | The `HashId` of the Region to filter by. |

The columns are `Display Code`, `Description`, `Industry Code`, `Output per Worker`, `Labor Income per Worker`, `Employee Compensation per Employee`, `Proprietor Income per Proprietor`, `Taxes on Production and Imports per Worker`, and `Other Property Income per Worker`.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/industry-averages/can`

The same report for a Canadian Region.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| hashId              | query | str  | The `HashId` of the Region to filter by. |

The columns are `Display Code`, `Description`, `Industry Code`, `Output per Worker`, `Labor Income per Worker`, `Employee Compensation per Employee`, `Gross Mixed Income per Proprietor`, `Other Taxes on Production per Worker`, and `Gross Operating Surplus per Worker`.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/industry-averages/intl`

The same report for an International Region.

| Parameter           | Spec  | Type | Details                                  |
| ------------------- | ----- | ---- | ---------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.   |
| hashId              | query | str  | The `HashId` of the Region to filter by. |

The columns are `Display Code`, `Description`, `Industry Code`, `Output per Worker`, `Labor Income per Worker`, `Employee Compensation per Employee`, `Other Taxes on Production per Worker`, and `Gross Operating Surplus per Worker`. There is no per-proprietor column.

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/industry-averages?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Display Code,Description,Industry Code,Output per Worker,Labor Income per Worker,Employee Compensation per Employee,Proprietor Income per Proprietor,Taxes on Production and Imports per Worker,Other Property Income per Worker
> 1,Oilseed farming,1,479535.293524763,41845.8916558602,61100.1118646292,25131.7604043622,18414.2566198031,409744.69474169
> 2,Grain farming,2,389111.485979746,33876.2156281338,80692.4634303221,10735.7412083748,-47699.5295640294,66370.1098505733
> ```
