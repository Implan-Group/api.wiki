# API Documentation

IMPLAN provides a [REST](https://en.wikipedia.org/wiki/REST) API that includes most of the functionality of [Implan.com](https://app.implan.com/).
These documents describe the format, function, and use of the API.

This document assumes a working knowledge of IMPLAN Cloud and its workflow; further information can be found on [support.implan.com].

---

## Endpoint Details

The API is available at [https://api.implan.com/], all endpoints are listed in these documents as relative paths from this root.
All requests and responses are expected to use UTF-8.

---

## Rate Limits

Submitting too many authorization requests in a short period time runs the risk of a temporary ban. Please follow the guidelines in [[Authorization]] to avoid triggering this.

Some endpoints have rate limits to ensure smooth operation for all customers. Submitting more than the indicated number of requests may result in `429 Too Many Requests` response -- continued API requests may result in a temporary ban.

| Endpoints      | Max Requests |
| -------------- | ------------ |
| Industry Codes | 10 / min     |
| Data Sets      | 10 / min     |
| Region Models  | 5 / min      |
| Instant Impact | 5 / second   |
| Batch          | 6 / min      |

There is also a maximum number of 2,500 events per any type of Request.

---

## Placeholders

When specifying endpoints, placeholder parameters will be indicated with braces. These must be replaced, braces and all, with valid values in order for the endpoints to work.

_e.g._ `/api/v1/fake-endpoint/{aggregationSchemeId}` indicates that the `{aggregationSchemeId}` placeholder should be replaced with a valid [[Aggregation Schemes|aggregation scheme id]] such as `/api/v1/fake-endpoint/14`.

---

## Postman

There is a [Postman](https://www.postman.com/) reference collection located [here](https://github.com/Implan-Group/api/blob/main/IMPLAN-API.postman_collection.json).