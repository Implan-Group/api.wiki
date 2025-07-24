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

## Requests

All requests to `api.implan.com` must:
- Use [HTTPS](https://en.wikipedia.org/wiki/HTTPS)
- Must include a valid [JWT](https://en.wikipedia.org/wiki/JSON_Web_Token)
	- see [[Authorization]] for information on retrieving that token
- Any included body must be valid json and include a `Content-Type` header of `application/json`

### Placeholders

In the endpoint URLs, placeholder parameters will be indicated as `camelCase` variables surrounded by brackets. These _must_ be replaced with valid values, brackets and all.

`/api/v1/fake-endpoint/{aggregationSchemeId}` indicates that the `{aggregationSchemeId}` placeholder should be replaced with a valid [[Aggregation Schemes|aggregation scheme id]] such as `/api/v1/fake-endpoint/14`

---

## Responses

All responses will include a `Content-Type` header that describes their content.
Most endpoints will return `application/json`, and examples have been provided for most endpoints. 

> [!Note]
> Please be aware that any json examples can be incomplete or have incorrect identifiers, they have been provided primarily for debugging purposes.

---

## Postman

There is a [Postman](https://www.postman.com/) reference collection located [here](https://github.com/Implan-Group/api/blob/main/IMPLAN-API.postman_collection.json)