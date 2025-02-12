# {TITLE}
<p>
{description - what this endpoint does}
</p>
<p>
{description - why this endpoint is needed} 
</p>
<p>
> [!NOTE]  
> {Links to other articles external to the wiki (like Implan support)}
</p>

## Request(s)
`METHOD {api_domain}api/v1/PATH/TO/ENDPOINT/{AggregationSchemeId}/PAGE?hashId={HashId}`
- [[AggregationSchemeId|AggregationSchemes]]
- [[HashId|HashIds]]

### Request Notes
> [!NOTE]  
> Additional information that might be relevant to making the request

## Response
- The expected response is `empty|json|csv|`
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
|   CSV   | Header | Rows |
|:-------:|:-------|:-----|
| Example | Output | Here |

### Response Notes
> [!NOTE]  
> Additional information that might be relevant to understanding the response

## Additional Information
- {Links to workflows}