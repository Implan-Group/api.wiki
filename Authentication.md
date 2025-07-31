# Authentication

A [Json Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) containing Authentication information is required to be sent with _every_ Request (except to the `auth` endpoint below).
Include this token in the Request headers as `Authorization`=`{token}`.
Please note that the token must start with `Bearer `.

A bearer token is valid for 24 hours after acquisition.

It is required that you cache this token for re-use. 
Requesting too many tokens in too short a time can result in `429 Too Many Requests` or `503 Service Unavailable` responses.
Continued authentication attempts can result in temporary API bans and/or additional costs.

---

## `POST /api/auth`

| Parameter | Spec | Type | Details                                                                    |
| --------- | ---- | ---- | -------------------------------------------------------------------------- |
| body      | body | json | A json body containing your IMPLAN username and password must be included. |

### Example Body:

```json
{
	"username": "{USERNAME}",
	"password": "{PASSWORD}"
}
```


### Example Response:
```
Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6Il95RlFIVmtRd1ptaU0yaWpUaldZeSJ9.eyJzZXNzaW9uTGlmZXRpbWUiOjgsImlkbGVTZXNzaW9uTGlmZXRpbWUiOjgsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2VtYWlsYWRkcmVzcyI6ImVhc3Rlci5lZ2dAaW1wbGFuLmNvbSIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2dpdmVubmFtZSI6IkVhc3RlciIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL3N1cm5hbWUiOiJFZ2ciLCJpc0V6UHJveHlVc2VyIjpmYWxzZSwiaXNzIjoiaHR0cHM6Ly9sb2dpbi5pbXBsYW4uY29tLyIsInN1YiI6ImF1dGgwfGRlYWRiZWVmIiwiYXVkIjpbImh0dHBzOi8vc2VydmljZXMuaW1wbGFuLmNvbSJdLCJpYXQiOjIwMDAwMDAwMDEsImV4cCI6MjAwMDAwMDAwMSwic2NvcGUiOiJvcGVuaWQgcHJvZmlsZSBlbWFpbCIsImF6cCI6IjEzMzd8LXw0Pjw-PDB8MiJ9.o75LYtAVljjNjVZvTpxxG8P3TWSPoCzSv6IOwwv__M4wNnTnmucDtPfazSrBwzDWlfU5VU55LvvzSviJY1dQA8eHiW1z4xkFfnkvZJQ9eHHpgScvrp4oKXL98cE002iAf87R7RQUWP0-ZqWx2h366mjbaIwzS-S8JzNk9K7tjL4OWGDoEIq5oWxD37EFROFLLxDB5-zzW7CBm8Rh77M7Rx_hPAFvLrnI1w_X6QCVfa9eOnDjxWLru1w21GZX3v8MUdu0ib25lolfMg-4rGsTbXgIQdsLVI4XPx0WThyz-8cKbE3hI_AZ_egxibEeP31yhfcgm3mFxtpVaw5gl1KyHw
```