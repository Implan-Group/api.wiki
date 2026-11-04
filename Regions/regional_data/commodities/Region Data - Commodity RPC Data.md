# Region Data - Commodity RPC Data

Reads a Region's Commodity Regional Purchase Coefficient (RPC) data, and builds a customized Region from changed RPC values.

---

## 🖽 The Commodity RPC Data Object

| Property                 | Type  | Details                                          |
| ------------------------ | ----- | ------------------------------------------------ |
| isCustomized             | bool  | Whether or not this is a Customized Region.      |
| commodityRpcEconomicData | array[Commodity RPC Economic Data] | A list of `Commodity RPC Economic Data` objects. |

---

## 🖽 The Commodity RPC Economic Data Object

| Property                  | Type  | Details |
| ------------------------- | ----- | ------- |
| commodityId               | int   | The IMPLAN commodity identifier. |
| commodityDescription      | str   | The commodity's display code and description. |
| totalCommoditySupply      | float | The total supply (production) of the commodity in the Region, in dollars. |
| totalGrossCommodityDemand | float | The total gross demand for the commodity in the Region, in dollars. |
| localUseOfLocalSupply     | float | The dollar value of local demand met by locally produced supply. |
| localUseRatio             | float | The ratio of local use of local supply to total local supply. |
| averageRpc                | float | The average Regional Purchase Coefficient (RPC) - the share of local demand for the commodity that is met by local supply. This is the value customized by the Average RPC customization endpoint. |
| foreignExport             | float | The value of the commodity exported outside the country, in dollars. |
| foreignImport             | float | The value of the commodity imported from outside the country, in dollars. |
| isModifiable              | bool  | Whether this commodity's RPC can be customized (false for aggregate commodities marked with '*'). |

---

## 🖽 The Customized Commodity RPC Economic Data Object

| Property                          | Type                                         | Details |
| --------------------------------- | -------------------------------------------- | ------- |
| modelName                         | str                                          | The name for the customized model. |
| hashId                            | str❔                                        | The HashId of the base Region. Supply exactly one of `hashId`, `urid`, or `userModelId`. |
| urid                              | int❔                                        | The Urid of the base Region. Supply exactly one of `hashId`, `urid`, or `userModelId`. |
| userModelId                       | int❔                                        | The UserModelId of the base Region. Supply exactly one of `hashId`, `urid`, or `userModelId`. |
| customizedAverageCommodityRpcData | array[Commodity RPC Economic Data]           | The customized average RPC data for the Commodities being changed. |

---

# `GET /api/v1/region/EconomicCommodityRPCData/{aggregationSchemeId}`

This endpoint returns region specific average commodity RPC data to use as a starting place for making RPC customizations.

| Parameter           | Spec  | Type  | Details                                       |
| ------------------- | ----- | ----- | --------------------------------------------- |
| aggregationSchemeId | route | int   | The `Aggregation Scheme` to filter by.        |
| hashId              | query | str❔ | The `HashId` of the Region to filter by.      |
| urid                | query | int❔ | The `Urid` of the Region to filter by.        |
| userModelId         | query | int❔ | The `UserModelId` of the Region to filter by. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/region/EconomicCommodityRPCData/14?hashId=Rgxp47ZPxK`

#### 📥 Response

> ```json
> {
>     "isCustomized": false,
>     "commodityRpcEconomicData": [
>         {
>             "commodityId": 63,
>             "commodityDescription": "3001 - Oilseeds",
>             "totalCommoditySupply": 16267298.991451077,
>             "totalGrossCommodityDemand": 115032634.26051551,
>             "localUseOfLocalSupply": 1190551.75079787,
>             "localUseRatio": 0.0731868118624693,
>             "averageRpc": 0.0103496869253783,
>             "foreignExport": 6320013.29178982,
>             "foreignImport": 3818656.78860964,
>             "isModifiable": true
>         }
>     ]
> }
> ```

---

# `POST /api/v1/region/build/CustomizeAverageRPC/{aggregationSchemeId}`

This endpoint initiates a new model build that incorporates user provided average commodity RPC customizations. It counts against the Region Models limit of 5 model builds a minute. Only the commodity RPCs being customized need to be provided in the request body customization array. All fields must be provided for each customization.

| Parameter           | Spec  | Type | Details                                                     |
| ------------------- | ----- | ---- | ----------------------------------------------------------- |
| aggregationSchemeId | route | int  | The `Aggregation Scheme` to filter by.                      |
| body                | body  | str  | A list of `Customized Commodity RPC Economic Data` objects. |

---

## 🧾 Example

#### 📤 Request

> `POST /api/v1/region/build/CustomizeAverageRPC/14`

> ```json
> {
>     "modelName": "Customized RPC Model Name",
>     "urid": 1860086,
>     "userModelId": null,
>     "hashId": null,
>     "customizedAverageCommodityRpcData": [
>         {
>             "commodityId": 1692,
>             "totalCommoditySupply": 900295642.7288595,
>             "totalGrossCommodityDemand": 1211386790.0792594,
>             "localUseOfLocalSupply": 558183298.491892,
>             "localUseRatio": 0.62,
>             "averageRpc": 0.46078040726808,
>             "foreignExport": 321401686.28834397,
>             "foreignImport": 37396301.58874131
>         }
>     ]
> }
> ```

#### 📥 Response
