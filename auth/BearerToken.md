# `POST /api/auth`

You must include a json body that contains your IMPLAN Username and Password (the same that you use to login to [https://app.implan.com]:
```json
{
	"username": "{USER_NAME}",
	"password": "{PASSWORD}"
}
```

## Response

If you have submitted too many authorization requests recently, a `429 Too Many Requests` or `503 Service Unavailable` response may be returned.

