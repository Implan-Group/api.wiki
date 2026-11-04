# Impact Results

These endpoints all return data from a successful impact run. Read them only once [[Get Impact Status]] answers `Complete`.

## Filters

The CSV reports (Summary and Detailed Economic Indicators, Summary and Detailed Taxes) take the same optional filters on the query string:

- `year`: the `Dollar Year` the results are expressed in. Left unset, your account's dollar-year preference is used, so set it to keep results comparable.
- `regions` and `groups`: values written as the reports show them, with the data year in brackets: `Oregon (2024)`, not `Oregon`. A value that matches nothing answers `400 Bad Request` naming it, rather than an empty report.
- `impacts`: `Direct`, `Indirect`, and `Induced`.
- `events` and `eventTags`: Event titles and Event Tags.
- A list repeats the parameter once per value, such as `impacts=Direct&impacts=Indirect`, rather than joining the values with commas.

[[Results - Estimated Growth Percentage]] takes the same filters in a JSON body instead, with all five lists required.

---

## 🌐 Endpoints

- [[Deflators]]
- [[Dollar Years]]

- [[Results - Detailed Economic Indicators]]
- [[Results - Summary Economic Indicators]]
- [[Results - Detailed Taxes]]
- [[Results - Summary Taxes]]
- [[Results - Environmental Impact - Industry Detail]]
- [[Results - Environmental Impact - Industry Summary]]
- [[Results - Environmental Impact - Land Use Crop Equivalents]]
- [[Results - Environmental Impact - Species Years Damaged by Land Use]]
- [[Results - Environmental Impact - Global Warming Potential by Impact]]
- [[Results - Environmental Impact - Global Warming Potential by Industry]]
- [[Results - Environmental Impact - Global Warming Potential by Scope and Time Horizon]]
- [[Results - Environmental Impact - One Hundred Year Global Warming Potential by Industry and Scope]]
- [[Results - Estimated Growth Percentage]]
- [[Results - Occupation]]
- [[Results - Occupation Averages]]
- [[Results - Occupation Core Competencies]]
- [[Results - Totals]]
