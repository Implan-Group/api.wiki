# Region Types

A Region Type is a measure of a particular geographic region, from small local regions like zip/cd/msa to large regions like countries.

---
## Country
- A country, such as `The United States`, `Canada`, or `Japan`

## State
- A US State such as `Oregon` or `Wisconsin`
- A US Territory such as `Guam` or `Puerto Rico`
- A Canadian Province such as `Alberta` or `British Columbia`

## County
- A county inside of a US State such as `Mecklenburg County, NC`

## Zipcode
- A US 5-digit zip code such as `54742`

## Metropolitan Statistical Area ([MSA](https://en.wikipedia.org/wiki/Metropolitan_statistical_area))
- A US metropolitan statistical area such as `Eau Claire  WI MSA`

## Congressional District ([CD](https://en.wikipedia.org/wiki/Congressional_district))
- A US congressional district such as `OR-03` (Oregon's 3rd Congressional District)

---

# `GET /api/v1/region/RegionTypes

Returns a list of all valid Region Types that can be used for Region Type filtering in other Regional endpoints.

---

## Example:

```json
// ❗this is only example data
[
    "Country",
    "State",
    "Msa",
    "County",
    "CongressionalDistrict",
    "Zipcode"
]
```
