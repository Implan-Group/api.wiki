# Responses

Most endpoints will return their response a `utf-8`-encoded `json`. The [[Impact Results]] reports answer CSV, and a few endpoints, such as [[Get Impact Status]], answer plain text.

---

## Response Objects

All response Objects will have definitions in this document, look for the🖽 emoji. These definitions will be in a table:

| Property | Type   | Details   |
| -------- | ------ | --------- |
| {name}   | {type} | {details} |

- **name**
	- The name of the Property.
	-  Whether `camelCase` or `PascalCase`, the parameter is expected to be declared exactly.
- **type**
	- The type of data stored in this Property.
	- These are the same types as in [[Parameters|Requests#parameters]] except that all will be returned -- none are optional.
- **details**
	- Additional details about the value, such as links to other Wiki documents or examples.

---

## Errors

A request that fails answers with a `4xx` or `5xx` status and a body in the [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem details format, carrying `title`, `detail`, `status`, and `traceId`. Read `title` and `detail` for what went wrong. Quote the `traceId` when you contact support: it identifies the exact request.

---

## Examples

Example responses are included with most endpoints.

> [!WARNING]
> Example responses should only be used for reference; they are often only partial examples of fake data.
