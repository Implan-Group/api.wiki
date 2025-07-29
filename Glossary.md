# Glossary

You can find a detailed [Glossary](https://support.implan.com/hc/en-us/sections/16901820111003-Glossary) of economic terms on [support.implan.com], including more information on [Events](https://support.implan.com/hc/en-us/articles/115009668408-Event) and [Groups](https://support.implan.com/hc/en-us/articles/360042981553-Groups)

---

## HashId

A Hash Identifier (`hashid`) is associated with a specific [[Regions|Region]], which may be a country, state, metropolitan statistical area (MSA), county, congressional district (CD), zip code, combined, or customized region. This is a way to identify a geography before economic modeling data (such as multipliers) has been created.
A HashId is a sequence of letters and numbers, such as `Bzxjpp2YbN` or `rDalqKB8bq`

> [!Info]
> HashId may be referred to as `HashId`, `hashId`, or `hashid` interchangably.

---

### URID

A Universal Region Identifier (`urid`) is the former way to refer to a unique [[Regions|Region]]. 
A urid is a number, such as `1742924` and `1738375`

> [!Info]
> The proper term is `Urid` or `urid`, _not_ `UrId` nor `urId`.

---

## Model Data Types

- `int` - A `integer` value, usually positive. No decimal places allowed.
	- `14710`, `1742924`
- `float` - A `floating-point` value, these allow for decimals
	- `1000.0`, `9872384.23492`
- `string` - A `utf-8` encoded sequence of characters
	- `"North Carolina"`, `"Example Project 25-24-07"`
- `array` - A list of values of a specific type
	- `array[int]` would be a list of `ints`, `array[str]` would be a list of `strs`
- `guid` - A [guid | uuid](https://en.wikipedia.org/wiki/Universally_unique_identifier)
	- These should be represented in the `8-4-4-4-12` form of `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, upper or lower case is fine.
	- `b91b0025-7bb1-4046-a968-4c73190f23ea` <- Example
- `date` - A date value
	- Either in the [ISO-9601](https://en.wikipedia.org/wiki/ISO_8601) format of `YYYY-MM-DD` or in the US format of `MM/DD/YYYY`
	- `"2025-24-07"` or `"7/24/2025"`
- `bool` - A boolean value of `true` or `false`
- `null` - Indicates the absence of a value -- which is different than zero:
![0 vs Null](images/0vsNull.png)

### Optional Values

- Some Model Properties and Endpoint Parameters are optional, this will be indicated by their Type having a ❔emoji after it.
	- `int❔` would be an optional int value

---

## REST Requests

### Query Parameters
- https://en.wikipedia.org/wiki/Query_string
- These are always _optional_.