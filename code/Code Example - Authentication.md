# Code Example - Authentication

The following are examples of [[Authentication]] to the Impact API in several programming languages.

All of them do the same three things: POST a JSON object with lowercase `username` and `password` to `https://api.implan.com/api/auth`, read the response body, and keep it. The response body **is** the token, and it already carries its `Bearer ` prefix, so it goes into the `Authorization` header of later requests exactly as received.

Runnable versions of these, with the token cache and error handling wired up, are in [sampleCode](https://github.com/Implan-Group/api/tree/main/sampleCode).

---

## `C#`

```csharp
// create a new HttpClient to make the Request
using var client = new HttpClient();
// setup your Implan credentials
var credentials = new Credentials
{
    Username = "{username}",
    Password = "{password}"
};
// POST the request to the auth endpoint.
// PostAsJsonAsync sends Content-Type: application/json, which this endpoint needs.
using var response = await client.PostAsJsonAsync("https://api.implan.com/api/auth", credentials);
response.EnsureSuccessStatusCode();

// the response is the bearer token, in the form "Bearer {token}"
string token = await response.Content.ReadAsStringAsync();

// need some class to hold the credentials
public class Credentials
{
    public string Username { get; set; }
    public string Password { get; set; }
}
```

---

## `Python`

```python
import requests
from requests import Response

# The API Auth Endpoint
url: str = "https://api.implan.com/api/auth"

# Credentials to be sent
credentials: dict = {
    "username": "{username}",
    "password": "{password}"
}

# POST the request. `json=` sends Content-Type: application/json, which this
# endpoint needs.
response: Response = requests.post(url, json=credentials, timeout=60)
response.raise_for_status()

# The response is 'Bearer {token}'
token: str = response.text.strip()
```

---

## R

```r
library(httr2)

# POST the request. req_body_json() sends Content-Type: application/json, which
# this endpoint needs, and switches the method to POST.
response <- request("https://api.implan.com/api/auth") |>
  req_body_json(list(username = "{username}", password = "{password}")) |>
  req_timeout(60) |>
  req_perform()

# The response is 'Bearer {token}'
token <- trimws(resp_body_string(response))
```

---

## Java

```java
HttpResponse<String> response = Unirest.post("https://api.implan.com/api/auth")
  .header("Content-Type", "application/json")
  .body("{\"username\": \"{username}\", \"password\": \"{password}\"}")
  .asString();

// The response is "Bearer {token}"
String token = response.getBody().trim();
```

---

## Two rules that apply in every language

**Cache the token and reuse it.** A token is valid for 24 hours. Authenticating on every call is unnecessary, is not supported, and repeated requests in a short period can earn a temporary ban on the account. Write the token somewhere your next run can read it, check that it still works with one cheap authenticated call such as `GET /api/v1/region/RegionTypes`, and only POST to `/api/auth` again when that check fails. Every sample in [sampleCode](https://github.com/Implan-Group/api/tree/main/sampleCode) implements this pattern.

**Never print or log the token.** It is a credential, and for the next 24 hours it is as good as the password that produced it. Keep it out of consoles, log files, and screenshots. The samples redact the `Authorization` header everywhere they write a request out.

---
