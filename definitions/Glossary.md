# Glossary

You can find a detailed [Glossary](https://support.implan.com/hc/en-us/sections/16901820111003-Glossary) of economic terms on [support.implan.com], including more information on [Events](https://support.implan.com/hc/en-us/articles/115009668408-Event) and [Groups](https://support.implan.com/hc/en-us/articles/360042981553-Groups)

---

## Regional Identifiers

There are several different identifiers used to refer to a particular Region.

> [!NOTE]
> Any endpoint that can accept a `HashId`, `Urid`, or `UserModelId` as part of a query parameter will only accept _one_ of those identifiers. Attempting to specify more than one will result in an error.

> [!WARNING]
> `URID` and `UserModelId` are slowly being phased out in support of `HashId`. Future endpoints will not support anything other than `HashId`.


### HashId

A Hash Identifier (`hashid`) is associated with a specific [[Regions|Region]], which may be a country, state, metropolitan statistical area (MSA), county, congressional district (CD), zip code, combined, or customized region. This is a way to identify a geography before economic modeling data (such as multipliers) has been created.
A HashId is a sequence of letters and numbers, such as `Bzxjpp2YbN` or `rDalqKB8bq`

> [!INFO]
> `HashId` may be referred to as `HashId`, `hashId`, or `hashid` interchangeably.

### URID

A Universal Region Identifier (`urid`) is the former way to refer to a unique [[Regions|Region]]. 
A Urid is a number, such as `1742924` and `1738375`

> [!NOTE]
> The proper term is `Urid` or `urid`, _not_ `UrId` nor `urId`.

> [!WARNING]
> `Urid` support is slowly being phased out.


### UserModelId

A User Model Identifier (`UserModelId`)  refers to a Region created by a user (customized and/or combined). This was the old way to refer to a non-IMPLAN region and has mostly been deprectiated.

> [!WARNING]
> `UserModelIds` are no longer supported for the API.

---

# ???

https://support.implan.com/hc/en-us/articles/360039290593-Switching-to-2023

## Data Year

## Dollar Year

## Scaling Factor