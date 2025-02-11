# {TITLE}
{description}

### Request
`METHOD {api_domain}api/v1/PATH/TO/ENDPOINT/{AggregationSchemeId}/PAGE?hashId={HashId}`
- `AggregationSchemeId` - The [[Aggregation Scheme|AggregationSchemes]]
- `HashId` - The [[Hash Identifier|HashIds]]

##### Request Notes
- {notes}

### Response
There will be a `empty|json|csv|???` response from this endpoint (that contains:)

- Industry Code
- Description
- Total Output
- Wage and Salary Employment
- Employee Compensation
- Proprietor Employment
- Proprietor Income
- Other Property Income
- Taxes on Production and Imports Net of Subsidies

##### Response Notes
- The final two columns will be named `Gross Operating Surplus` and `Other Taxes on Production Net of Subsidies` in the case of International, to more accurately reflect the data.