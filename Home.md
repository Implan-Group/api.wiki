# Home

IMPLAN provides a [REST](https://en.wikipedia.org/wiki/REST) API that includes most of the functionality of [IMPLAN Cloud](https://app.implan.com/).

These documents describe the format, function, and use of the API and assume a working knowledge of IMPLAN Cloud and its workflow.

> [!NOTE]
> You can easily search the contents of this Wiki using the search bar on the right!
> Click on the `> Pages` dropdown above the table-of-contents and it will appear.

> [!TIP]
> There is a newer version of the API coming!\
> [Impact Api v2](https://github.com/Implan-Group/impact-api-v2)
> There will be fewer updates coming to this `v1` API and it will remain functional until `v2` has met a minimum feature parity.

#### 🔗 Links
- https://support.implan.com
- [Glossary](https://support.implan.com/hc/en-us/sections/16901820111003-Glossary) of economic terms.

---

## API Endpoint Details

The API is available at https://api.implan.com, all endpoints are listed in these documents as relative paths from this root.

- [[Requests]]
- [[Responses]]
- [OpenAPI specification](https://github.com/Implan-Group/api/blob/main/openapi/impact-api-v1.json): an OpenAPI 3.1 document for the endpoints in these pages, generated from the API and checked against the production gateway. Two routes are documented here but not yet in it: [[Results - Totals]] and the CSV upload on [[Combine Regions]]. Import it into Postman, Swagger UI, or a client generator.

---

## Rate Limits

Submitting too many authorization requests in a short period time runs the risk of a temporary ban. Please follow the guidelines in [[Authentication]] to avoid triggering this.

Some endpoints have rate limits to ensure smooth operation for all customers. Submitting more than the indicated number of requests may result in `429 Too Many Requests` response -- continued API requests may result in a temporary ban.

| Endpoints      | Max Requests |
| -------------- | ------------ |
| Industry Codes | 10 / min     |
| Datasets       | 10 / min     |
| Region Models  | 5 / min      |

The Region Models limit counts model builds, such as combining Regions, not reads.

---

## Postman Collection

Accompanying this Impact API Wiki is a [Postman](https://www.postman.com/) collection containing all the endpoints listed here. It is generated from the same source as the [OpenAPI specification](https://github.com/Implan-Group/api/blob/main/openapi/impact-api-v1.json).

It is available to download [HERE](https://github.com/Implan-Group/api/blob/main/IMPLAN-API.postman_collection.json).
