# Region Environmental Damages Greenhouse Gases

Only Environmental Outputs from the Greenhouse Gases Category have been included. There may be other Environmental Outputs that contribute to global warming in other Environmental Categories. Global warming is just one factor that can damage human health and terrestrial and freshwater ecosystems.

> [!NOTE]
> As part of the transition towards HashIds, they are the only type of Regional Identifier supported by this endpoint.

> [!CAUTION]
> This data is only available for US regions.

---

# `GET /api/v1/regions/export/{aggregationSchemeId}/greenhouse-gas-damages/{hashId}`

This endpoint provides a CSV file containing environmental data as found in IMPLAN Cloud under `Region Details -> Environmental -> Damages from Greenhouse Gasses`.

| Parameter                    | Spec  | Type  | Details                                                                                      |
|------------------------------|-------|-------|----------------------------------------------------------------------------------------------|
| aggregationSchemeId          | route | int   | The `Aggregation Scheme` to filter by.                                                       |
| hashId                       | route | str   | The `HashId` of the Region.                                                                  |
| industryCode                 | query | int❔ | An optional `Industry Code` to filter the data further.                                      |
| environmentalDataSpecificity | query | str   | The environmental data specificity (`National` or `Subnational`). `National` is the default. |

See the comment on the Region Data - Environmental page for more regarding Environmental Data Specificity.
- [[Region Data - Environmental]]

---

## 🧾Example

#### 📤 Request

> `GET /api/v1/regions/export/14/greenhouse-gas-damages/9pbP1nM0VN?environmentalDataSpecificity=National`

#### 📥 Response

> ```csv
> Industry,GWP20,GWP100,GWP1000
> 1 - Oilseed farming,3149580.0,3488308.0,1293081.0
> 2 - Grain farming,554615353.0,487812936.0,146348841.0
> ```