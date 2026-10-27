# Industries

An Industry is identified by its code within an Industry Set. These endpoints list the Industry Sets and the Industry Codes in each.

#### 🔗 Links
- https://support.implan.com/hc/en-us/articles/360040840994-Picking-an-Industry
- https://support.implan.com/hc/en-us/articles/360034895094-Industry-Scheme

---

## 🖽 The Industry Code Object

An Industry Code refers to a particular industry in an `Industry Set`. The same code means different industries in different Industry Sets: Full-service restaurants is 491 in the 528 set and 509 in the 546 set. Look an industry up by its description in the scheme you are using, or check the description that comes back with the code.

| Property    | Type | Details                                                                                            |
| :---------- | :--- | :------------------------------------------------------------------------------------------------- |
| id          | int  | An internal identifier used to separate different versions of the same Industry in different Sets. |
| code        | int  | The `IndustryCode` itself.                                                                         |
| description | str  | A description of the Industry this Code represents.                                                |

---

## 🖽 The Industry Set Object

An Industry Set is a particular grouping of all the Industries in a Country.

| Property                   | Type  | Details                                                                                                                                   |
| :------------------------- | :---- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| id                         | int   | The Industry Set's Identifier, often referred to as the `IndustrySetId`.                                                                  |
| description                | str   | A description of the Industry Set.                                                                                                        |
| defaultAggregationSchemeId | int❔  | A possible default `Aggregation Scheme` for this Industry Set, if one exists.                |
| activeStatus               | bool❔ | If `true`, this Industry Set is actively being supported.  If `null` or `false`, this Industry Set has been depreciated.                |
| isDefault                  | bool❔ | If `true`, this is the default Industry Set for the US.  If `null` or `false`, this is not the default Industry Set for the US.         |
| mapTypeId                  | int   | The identifier of the map type (geography) the Industry Set applies to. |
| isNaicsCompatible          | bool  | Whether or not this Industry Set is compatible with [NAICS](https://en.wikipedia.org/wiki/North_American_Industry_Classification_System). |

---

## 🌐 Endpoints

- [[Get Industry Sets]]
- [[Industry Codes by Industry Set]]
- [[Industry Codes by Aggregation Scheme]]
