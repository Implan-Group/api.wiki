# Regional Data - Multipliers

> [!NOTE]
> Unlike many other endpoints, one of `hashId`, `urid`, or `userModelId` _must_ be specified for any of these endpoints. Failure to specify exactly one of those values will result in an error.

> [!CAUTION]
> All Region Multipliers data is also available for Canadian and International Regions.

- [[RegionMultipliersSummary|Region Multipliers - Summary]]
- [[RegionMultipliersDetailed|Region Multipliers - Detailed]]
- [[RegionMultipliersPerMillionEffects|Region Multipliers - per Million Effects]]

---

## Effect Type

All multipliers endpoints require an `effectType` to filter the data, which varies for US and non-US Regions.

### US Regions
- Employment
- EmployeeCompensation
- ProprietorIncome,
- OtherPropertyIncome
- TaxesOnProductionAndImports
- LaborIncome
- Output
- TotalValueAdded

### Non-US Regions
- Employment
- EmployeeCompensation
- GrossOperatingSurplus
- OtherTaxesOnProductionNetOfSubsidies
- LaborIncome
- Output
- TotalValueAdded