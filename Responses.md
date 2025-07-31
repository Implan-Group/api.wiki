# REST Responses

Most endpoints will return a `json` Response. Details of the properties of the response object will be given in a table and an example response will usually be shown.

| Property | Type   | Details   |
| -------- | ------ | --------- |
| {name}   | {type} | {details} |

## `name`
The name of the Property. Whichever case is specified (`camelCase`, `PascalCase`) is the expected casing for Responses and Requests.

## `type`
The type of data stored in this Property. These are exactly the same as [[Requests#`type`]], except that all Properties will be returned -- none are Optional.

## `details`
Additional details about the value, such as links to other Wiki documents or examples.