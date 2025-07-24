# Authentication

Is is highly recommended that you cache the access token returned from authorization. This token will be valid for 24 hours. Repeated authorization requests may result in temporary bans from accessing the API.

---

## Retrieving the Token

`POST {api}/api/auth`





# Authentication - Retrieving Bearer access token
## General Authentication Architecture
It’s recommended that you implement a backend solution to communicate with the IMPLAN API.  You will need to include a bearer token when sending requests to the IMPLAN API.  This bearer token will be valid for 24 hours and it is expected that you will cache this token while it’s valid.

## Token Caching
The “access_token” is good for 24 hours.  It is required that you cache this token and use the token to make additional requests to the IMPLAN API.  Requesting excessive tokens  (eg. Getting a new token for every request) is not necessary and is not supported, and may incur additional cost or temporary disabling of your account if you exceed 1000 tokens per month.  Requesting additional tokens is supported for use cases such as system reboots.  Excessive access_token requests are not supported.

## Examples
Some code examples for obtaining the authentication token are provided in the [Appendix](#appendix).

## Endpoint
**POST {{api_domain}}api/auth**

## Expected Response

The expected response will be in this format:

![alt_text](/images/auth_response.png "auth response")
