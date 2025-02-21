# {Main Title}
<p>
{{ 
    Description  
    How to use this endpoint
}}
</p>
<p>
{{ 
    Description  
    Why this endpoint is needed
}}
</p>
<p>
{{ 
    Description  
    Links to support articles  
    Links to blog posts / webinars  
    Links to Workflow(s)
}}
</p>


## ⬆️ Request(s)
> [!NOTE]  
> Additional information that might be relevant to making the request(s)

### `METHOD {api_domain}api/v1/PATH/TO/ENDPOINT/{AggregationSchemeId}/PAGE?hashId={HashId}`
- [[AggregationSchemeId|AggregationSchemes]] - Aggregation Scheme Id
- [[HashId|HashIds]] - Hash Id


## ⬇️ Response
> [!NOTE]  
> Additional information that might be relevant to understanding the response
- The expected response is `empty|json|csv|??`

### Example Response:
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