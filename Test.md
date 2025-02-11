# {TITLE}
{description}

## Request(s)
`METHOD {api_domain}api/v1/PATH/TO/ENDPOINT/{AggregationSchemeId}/PAGE?hashId={HashId}`
- `AggregationSchemeId` - The [[Aggregation Scheme|AggregationSchemes]]
- `HashId` - The [[Hash Identifier|HashIds]]

#### Request Notes
- {notes}

## Response
There will be a `empty|json|csv|???` response from this endpoint (that contains:)
```json
[
  {
    "id": 59,
    "description": "2018",
    "isDefault": false
  },
  {
    "id": 77,
    "description": "2019",
    "isDefault": true
  }
]
```

#### Response Notes
- The final two columns will be named `Gross Operating Surplus` and `Other Taxes on Production Net of Subsidies` in the case of International, to more accurately reflect the data.

---
# H1
- Header 1

## H2
- Header 2

### H3
- Header 3

#### H4
- Header 4

##### H5
- Header 5

###### H6
- Header 6