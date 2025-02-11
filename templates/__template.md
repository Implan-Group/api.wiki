# {TITLE}
{description}

### Request
`METHOD {api_domain}api/v1/PATH/TO/ENDPOINT/{AggregationSchemeId}/PAGE?hashId={HashId}`
- `AggregationSchemeId` - The [[Aggregation Scheme|AggregationSchemes]]
- `HashId` - The [[Hash Identifier|HashIds]]
- One of `hashId`, `urid`, or `userModelId` _must_ be specified alongside this request
    - This is the ID for the Region

#### Response

- The API response will provide a CSV response with following fields for all industries:

* Industry Code
* Description
* Total Output
* Wage and Salary Employment
* Employee Compensation
* Proprietor Employment
* Proprietor Income
* Other Property Income
* Taxes on Production and Imports Net of Subsidies

- The final two columns will be named `Gross Operating Surplus` and `Other Taxes on Production Net of Subsidies` in the case of International, to more accurately reflect the data.