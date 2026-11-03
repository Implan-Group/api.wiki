# Authentication

A [Json Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) containing Authentication information is required to be sent with _every_ Request (except to the `auth` endpoint below).
Include this token in the Request headers as `Authorization`=`{token}`.
Please note that the token must start with `Bearer `.

A bearer token is valid for 24 hours after acquisition.

It is required that you cache this token for re-use.
Requesting too many tokens in too short a time can result in `429 Too Many Requests` or `503 Service Unavailable` responses.
Continued authentication attempts can result in temporary API bans and/or additional costs.

- Check a cached token with one cheap call, such as `GET /api/v1/region/RegionTypes`, and request a new token only when that call answers `401`. A `429` or a `503` means slow down, not sign in again.
- A `503` from `POST /api/auth` can also mean the authentication service is briefly unavailable (wait a minute and try again), or that API access has not been enabled on your account (contact your Customer Success Manager).
- Keep the cached token out of source control, logs, and screenshots: for 24 hours it is as good as the password that produced it.
- An access change, such as more Regions, reaches the API without a new token. If it hasn't appeared, Region access refreshes within 30 minutes and other account details within 10 hours.

---

# `POST /api/auth`

| Parameter | Spec | Type | Details                                                                    |
| --------- | ---- | ---- | -------------------------------------------------------------------------- |
| body      | body | json | A json body containing your IMPLAN username and password must be included. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/auth`

> ```json
> {
>     "username": "fake.user@example.com",
>     "password": "fake_password"
> }
> ```

#### 📥 Response

> The response body is the token. If your client sends `Accept: application/json`, it comes back as a JSON string in double quotes; strip the quotes before using it.
>
> ```
> Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzZXNzaW9uTGlmZXRpbWUiOjAsImlkbGVTZXNzaW9uTGlmZXRpbWUiOjAsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2VtYWlsYWRkcmVzcyI6ImZha2UudXNlckBleGFtcGxlLmNvbSIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2dpdmVubmFtZSI6IkZha2UiLCJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9zdXJuYW1lIjoiVXNlciIsImlzcyI6Imh0dHBzOi8vYXBwLmltcGxhbi5jb20vIiwic3ViIjoiYXV0aDB8ZGVhZGJlZWZjYWZlIiwiYXVkIjpbImh0dHBzOi8vc2VydmljZXMuaW1wbGFuLmNvbSJdLCJpYXQiOjE3NTUwMDAwMDAsImV4cCI6MTc1NTAwMDAwMCwic2NvcGUiOiJDb25ncmF0cywgeW91IGZvdW5kIG15IGVhc3RlciBlZ2chIiwiYXpwIjoiV2hhenAgd2l0aCB5b3U_In0.CPjOYKWrUee-x4rntlXsDRzZ_4JW3OcsrwdnH8x8s18
> ```
