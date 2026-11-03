# Region Data - Land Use Damages

Land Use is just one factor that can damage terrestrial ecosystems.

> [!NOTE]
> As part of the transition towards HashIds, they are the only type of Regional Identifier supported by this endpoint.

> [!CAUTION]
> This data is only available for US regions.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/land-use-damages/{hashId}`

This endpoint provides a CSV file containing environmental data as found in IMPLAN Cloud under `Region Details -> Environmental -> Damages from Land Use`.

| Parameter           | Spec  | Type  | Details                                                 |
| ------------------- | ----- | ----- | ------------------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.                  |
| hashId              | route | str   | The `HashId` of the Region.                             |
| industryCode        | query | int❔ | An optional `Industry Code` to filter the data further. |
| environmentalDataSpecificity | query | str❔  | The environmental data specificity (`National` or `Subnational`). `National` is the default. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/regions/export/14/land-use-damages/Rgxp47ZPxK`

#### 📥 Response

> ```csv
> Industry,AnnualCropEquivalent,SpeciesYears
> 1 - Oilseed farming,45833313.0,0.0
> 2 - Grain farming,2477576164.0,22.0
> ```
