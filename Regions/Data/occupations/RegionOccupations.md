# Regional Data - Occupational

All of these endpoints retrieve Occupational information about a particular IMPLAN Region.

> [!CAUTION]
> Occupational data is only available for US Regions.

---

## Occupation Codes (OCC)

- [Bureau of Labor Statistics - Occupations](https://www.bls.gov/oes/2023/may/oes_stru.htm)
- [IMPLAN - Occupation Data](https://support.implan.com/hc/en-us/articles/360052254333-Occupation-Data)
- [IMPLAN - Occupation and Core Competencies](https://support.implan.com/hc/en-us/articles/360051197853-Occupation-and-Core-Competency-Data)

---

## Occupation Aggregation Type / Level

There are 5 supported levels. These may be used by passing in their name (as a string) or their value (as an integer).

[support.implan.com](https://support.implan.com/hc/en-us/articles/360052254333-Occupation-Data#h_01H968S3AYPCZRAW3VXAE2D05T)

| Name   | Value | Details         |
| ------ | ----- | --------------- |
| Total  | 1     | All occupations |
| Major  | 2     | 2-digit         |
| Minor  | 3     | 3-digit         |
| Broad  | 4     | 4-digit         |
| Detail | 5     | 5-digit         |
