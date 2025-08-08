

---
### Delete Event (Delete)
Use this endpoint to delete an event.
#### Parameters
* Project Id (In Url)
* Event Id (In Url)
#### Response
Status Code 200 if event successfully deleted.
#### Endpoint
**DELETE {{api_domain}}api/v1/impact/project/{{projectGUID}}/event/{{eventGUID}}**


### Import Events (POST)
Use this endpoint along with the [Event Template](https://support.implan.com/hc/en-us/articles/360040713754-Using-the-Event-Template) to import events created in an excel file.
#### Parameters
Project Id (In URL)
#### Response
A status code of 200 if the event or events were successfully created.
#### Endpoint
**POST {{api_domain}}api/v1/impact/project/import/{{projectGUID}}**


### Create Group (Post)
#### Parameters
* Id (Optional)
* ProjectId (In URL)
* Title
* HashId or URID (required)
* Dollar Year
* DatasetId
* ScalingFactor (Optional - defaults to 1)
* GroupEvents (Optional)
#### Response
* id
* projectId
* hashId
* urid
* userModelId
* modelId
* title
* dollarYear
* scalingFactor
* dataSetId
* groupEvents
#### Endpoint
**POST {{api_domain}}api/v1/impact/project/{{project_guid}}/group**


### Get Group (Get)
#### Parameters
* Project ID (In Url)
#### Response
* id
* projectId
* hashId
* urid
* userModelId
* modelId
* title
* dollarYear
* scalingFactor
* dataSetId
* groupEvents
#### Endpoint
**GET {{api_domain}}api/v1/impact/project/{{project id}}/group/**


### Update Group (Put)
#### Parameters
* Id - Group ID (In URL)
* ProjectId (In Url)
* Title
* HashId or URID (required)
* Dollar Year
* DatasetId
* ScalingFactor (Optional - defaults to 1)
* GroupEvents (Optional)
#### Response
* id
* projectId
* hashId
* urid
* userModelId
* modelId
* title
* dollarYear
* scalingFactor
* dataSetId
* groupEvents
#### Endpoint
**PUT {{api_domain}}api/v1/impact/project/{{project id}}/group/{{group id}}**


### Delete Group (DELETE)
Use this endpoint to delete a group.
#### Parameters
* Project Id (In Url)
* Group Id (In Url)
#### Response
Status Code 200 if group was successfully deleted
#### Endpoint
**DELETE {{api_domain}}api/v1/impact/project/{{projectGUID}}/group/{{groupGUID}}**


## Run Impact (Post)
#### Parameters
* Project Id (in Url)
#### Response
* Run Id 
#### Endpoint
**PUT {{api_domain}}api/v1/impact/{{project id}}**


## Cancel Impact Run (Put)
#### Parameters
* Run Id
#### Response
* Confirmation
#### Endpoint
**PUT {{api_domain}}api/v1/impact/cancel/{{runId}}**


## Run Status (Get)
To provide an asynchronous environment, IMPLAN has developed an endpoint that you can poll for status updates. It is recommended to poll at an interval of 30 seconds to check for status. 
#### Parameters:
* Bearer Token
* Run Id (in URL)
#### Response
* Status code
#### Endpoint
**GET {{api_domain}}api/v1/impact/status/{{runId}}**
* Will return “Unknown”,  “New”,  “InProgress”,  “ReadyForWarehouse” , “Complete”, “Error”


# Results
After running an impact, you have these different options to get results.

## Dollar Years (GET)
This endpoint provides a list of possible dollar year deflators that can be applied to the results in many of the endpoints that follow.
#### Parameters
* Aggregation Scheme Id
* Dataset Id
#### Response
* Array of valid dollar years for the given aggregation scheme and dataset combo
#### Endpoint
**GET {{api_domain}}api/v1/dollar-years/{{aggregationSchemeId}}/{{datasetId}}**

# Deflators
## Get Deflators
- This endpoint retrieves a list of Deflators

### Parameters
- `Bearer Token`
- `aggregationSchemeId` (required)
- `dataSetId` (required)
- `deflatorType` (required)
  - Valid deflator types are:
    - **1** - Industry
    - **2** - Commodity
    - **4** - Other Institution
    - **7** - Household
    - **8** - Trade Institution
    - **9** - Value Added Factor
### Response
- A `json` array of deflator information, broken down into `dollar_year`, `code`, `value`, and `description` for all deflators matching the **Parameters**
```json
[
    {
        "dollar_year": 1997,
        "code": 1,
        "value": 0.598,
        "description": "Oilseed farming"
    },
    ...
    {
        "dollar_year": 2060,
        "code": 546,
        "value": 1.098,
        "description": "* Employment and payroll of federal govt, non-military"
    }
]
```
### Endpoint
- `GET {{api_domain}}api/v1/deflators/:aggregationSchemeId/:dataSetId/:deflatorType`


---
## Result Totals
- To provide an asynchronous environment, IMPLAN has developed an endpoint that you can call to return the final results when the analysis run has been completed.
#### Parameters
* Bearer Token
* User Email Address
* Analysis Run Id (Obtained from Impact Analysis Endpoint)
* Dollar Year (Optional) - Overrides the Dollar Year only for Results
#### Response
The API response when the impact analysis is complete will provide Direct, Indirect, and Induced estimates for the following outputs:
* Total Output
* Total Employment
* Total Wage and Salary Employment
* Total Proprietor Employment
* Total Labor Income
* Total Employee Compensation
* Total Proprietor Income
* Total Other Property Income
* Total Taxes on Production and Imports
* Total Federal Taxes
* Total State Taxes
* Total County Taxes
* Total Sub-County General Taxes
* Total Sub-County Special District Taxes
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/{{runId}}**
**GET {{api_domain}}api/v1/impact/results/{{runId}}?dollarYear=2020**

Call after Status API request returns “Complete”

Will return.
```json
[{
	"runId": 5923,
	"regionName": "group 1",
	"dataYear": "2019",
	"impactType": "Direct",
	"impactTypeId": 1,
	"output": 24.0,
	"employment": 4.0,
	"wagesalaryemployment": 2.4822851604905343,
	"proprietoremployment": 1.5177148395094657,
	"laborIncome": 7.0,
	"employeeCompensation": 2.0,
	"proprietorIncome": 5.0,
	"otherPropertyTypeIncome": 0.0,
	"taxOnProductionAndImports": 8.0,
	"subCountyGeneralTaxes": 1.101089247979291,
	"subCountySpecialDistrictsTaxes": 0.028253130986610593,
	"countyTaxes": 2.5595949962726197,
	"stateTaxes": 3.8802588214347797,
	"federalTaxes": 1.7467052842402941,
	"totalTaxes": 9.315901480913599
}, {
	"runId": 5923,
	"regionName": "group 1",
	"dataYear": "2019",
	"impactType": "Indirect",
	"impactTypeId": 2,
	"output": 9.699506942871064,
	"employment": 7.400741336145475E-05,
	"wagesalaryemployment": 4.8929139183874765E-05,
	"proprietoremployment": 2.5078274177579972E-05,
	"laborIncome": 3.1328411658052837,
	"employeeCompensation": 2.639137394626877,
	"proprietorIncome": 0.49370377117840725,
	"otherPropertyTypeIncome": 1.5189950934401746,
	"taxOnProductionAndImports": 0.328375904808993,
	"subCountyGeneralTaxes": 0.0459388732807516,
	"subCountySpecialDistrictsTaxes": 0.0011637874191108516,
	"countyTaxes": 0.10656839299602032,
	"stateTaxes": 0.24216331544802466,
	"federalTaxes": 0.6572300301071354,
	"totalTaxes": 1.053064399251043
}, {
	"runId": 5923,
	"regionName": "group 1",
	"dataYear": "2019",
	"impactType": "Induced",
	"impactTypeId": 3,
	"output": 8.249318632893182,
	"employment": 5.4272050051040594E-05,
	"wagesalaryemployment": 4.1573718824725244E-05,
	"proprietoremployment": 1.2698331226315353E-05,
	"laborIncome": 2.535111474066722,
	"employeeCompensation": 2.2261088294006215,
	"proprietorIncome": 0.30900264466610067,
	"otherPropertyTypeIncome": 1.8113055734548382,
	"taxOnProductionAndImports": 0.39273146899403416,
	"subCountyGeneralTaxes": 0.05462384320448541,
	"subCountySpecialDistrictsTaxes": 0.0013901409115902555,
	"countyTaxes": 0.12680935896957896,
	"stateTaxes": 0.2560977675589298,
	"federalTaxes": 0.5652103372346008,
	"totalTaxes": 1.0041314478791852
}]
```

## Detail Economic Indicators Export (Get)
This endpoint will provide Detailed Economic Indicators from an Impact Analysis
#### Parameters
* Bearer Token
* Analysis Run Id 
* Optional Filter Parameters
  * Filter Types
    * Year (dollar year)
    * Regions
    * Groups
    * Events
    * EventTags
#### Response
The API response when the analysis is complete will provide a CSV response with following fields:
* OriginRegion
* DestinationRegion
* EventName
* IndustryCode
* IndustryDescription
* ImpactType
* Output
* Employment
* WageAndSalaryEmployment
* ProprietorEmployment
* EmployeeCompensation
* ProprietorIncome
* TaxesOnProductionAndImports
* OtherPropertyIncome
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/ExportDetailEconomicIndicators/{{runId}}**
#### Example with Filters
**GET {{api_domain}}api/v1/impact/results/ExportDetailEconomicIndicators/{{runId}}?year=2023&impacts=Indirect**


## Detail Taxes Export (Get)
This endpoint will provide Detailed Tax Results from an Impact Analysis
#### Parameters
* Bearer Token
* Analysis Run Id 
* Optional Filter Parameters
  * Filter Types
    * Year (dollar year)
    * Regions
    * Groups
    * Events
    * EventTags
#### Response
The API response when the analysis is complete will provide a CSV response with following fields:
* GroupName
* EventName
* ModelName
* TaxSplitDescription
* ImpactType
* TransferCode
* TransferDescription
* PayingTypeCode
* PayingTypeDescription
* Value
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/DetailedTaxes/{{runId}}**
#### Example with Filters
**GET {{api_domain}}api/v1/impact/results/DetailedTaxes/{{runId}}?year=2023&impacts=Indirect**


## Summary Economic Indicators Export  (Get)
This endpoint will provide Summary Economic Indicators from an Impact Analysis
#### Parameters
* Bearer Token
* Analysis Run Id
* Optional Filter Parameters
  * Filter Types
    * Year (dollar year)
    * Regions
    * Groups
    * Events
    * EventTags
#### Response
The API response when the analysis is complete will provide a CSV response with following fields:
* GroupName
* EventName
* ModelName
* Impact
* Employment
* LaborIncome
* ValueAdded
* Output
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/SummaryEconomicIndicators/{{runId}}**
#### Example with Filters
GET {{api_domain}}api/v1/impact/results/SummaryEconomicIndicators/{{runId}}?year=2023&impacts=Indirect

---
## Summary Taxes Export
- This endpoint will provide Summary Tax Results from an Impact Analysis, and works with US, Canadian, and International projects

#### Request
`GET {{api_domain}}api/v1/impact/results/SummaryTaxes/{{runId}}`
- `RunId` is the last successful Run Id from running the Impacts for a Project
- Optional filters can be included in the path with `?{{name}}={{value}}` and `&{{name}}={{value}}` as usual:
    - `year` (number): The dollar year for the Report
    - `regions` (list of strings): Filter for which Regions to include in the Report
    - `impacts` (list of Impact Type) [`Direct`, `Indirect`, `Induced`]
    - `groups` (list of string): Which Groups to include
    - `events` (list of string): Which Events to include
    - `eventTags` (list of string): A filter for events to only include ones that have any of the specified Tags

#### Response
- The API response when the analysis is complete will provide a CSV File response
- For US and Canadian projects, the CSV will include the following columns:
    - GroupName
    - EventName
    - ModelName
    - Impact
    - SubCountyGeneral
    - SubCountySpecialDistricts
    - County
    - State
    - Federal
    - Total
- For International projects, the CSV will include these columns:
    - GroupName
    - EventName
    - ModelName
    - Impact
    - Total



## Estimated Growth Percentage
This endpoint will provide estimated industry growth percentage data from an Impact Analysis.
#### Parameters
* Bearer Token
* Analysis Run Id
* Dollar Year (in body)
* Regions (in body; *optional)
* Impacts (in body; *optional)
* Group Names (in body; *optional)
* Event Names (in body; *optional)
* Event Tags (in body; *optional)
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/EstimatedGrowthPercentage/{{runId}}**


## Impact Occupation (Get)
This endpoint will provide occupation results from an impact analysis.
#### Parameters
* Bearer Token
* Analysis Run Id 
* Occupation Aggregation Level (in body)
* Occupation Data Year (in body)
* Dollar Year (in body)
* Industry Code (in body)
* Regions (in body; *optional)
* Impacts (in body; *optional)
* Group Names (in body; *optional)
* Event Names (in body; *optional)
* Event Tags (in body; *optional)
#### Response
The API response when the analysis is complete will provide a CSV response with following fields:
* Occupation Code
* Occupation
* Wage and Salary Employment
* Wage and Salary Income
* Supplements to Wages and Salaries
* Employee Compensation
* Hours Worked
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/ImpactOccupation/{{runId}}**


## Impact Occupation Averages (Get)
This endpoint will provide occupation results averages from an impact analysis.
#### Parameters
* Bearer Token
* Analysis Run Id 
* Occupation Aggregation Level (in body)
* Occupation Data Year (in body)
* Dollar Year (in body)
* Industry Code (in body)
* Regions (in body; *optional)
* Impacts (in body; *optional)
* Group Names (in body; *optional)
* Event Names (in body; *optional)
* Event Tags (in body; *optional)
#### Response
The API response when the analysis is complete will provide a CSV response with following fields:
* Occupation Code
* Occupation
* Average Wage and Salary Income
* Average Supplements to Wages and Salaries
* Average Employee Compensation
* Average Hours per Year
* Average Wage and Salary Income per Hour
* Average Supplements to Wages and Salaries per Hour
* Average Employee Compensation per Hour
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/ImpactOccupationAverages/{{runId}}**


## Impact Occupation Core Competencies (Get)
This endpoint will provide occupation core competencies results from an impact analysis.
#### Parameters
* Bearer Token
* Analysis Run Id 
* Occupation Aggregation Level (in body)
* Occupation Data Year (in body)
* Industry Code (in body)
* Occupation Code (in body)
* Regions (in body; *optional)
* Impacts (in body; *optional)
* Group Names (in body; *optional)
* Event Names (in body; *optional)
* Event Tags (in body; *optional)
#### Response
The API response when the analysis is complete will provide a zip file with a collection of CSV files with different core competency results data.
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/ImpactOccupationCoreCompetencies/{{runId}}**


## Environment Impact Industry Summary (Get)
This endpoint will provide environment category impact results by industry from an impact analysis.
#### Parameters
* Bearer Token
* Analysis Run Id
* Dollar Year (in body)
* Environment Release String (in body)
* Environment Name (in body; *optional)
* Environment Categories (in body; *optional)
* Industry Code (in body; *optional)
* Regions (in body; *optional)
* Impacts (in body; *optional)
* Group Names (in body; *optional)
* Event Names (in body; *optional)
* Event Tags (in body; *optional)
* NaicsAggregationSchemeId (in body; *optional; only works with impacts run using the default U.S. Data aggregation scheme)
#### Response
The API response when the analysis is complete will provide a CSV file with environment category impact data by industry.
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/EnvironmentIndustrySummary/{{runId}}**


## Environment Impact Industry Details (Get)
This endpoint will provide detailed environment name environmental output impact results from an impact analysis.
#### Parameters
* Bearer Token
* Analysis Run Id
* Dollar Year (in body)
* Environment Release String (in body)
* Environment Name (in body; *optional)
* Environment Categories (in body; *optional)
* Industry Code (in body; *optional)
* Regions (in body; *optional)
* Impacts (in body; *optional)
* Group Names (in body; *optional)
* Event Names (in body; *optional)
* Event Tags (in body; *optional)
* NaicsAggregationSchemeId (in body; *optional; only works with impacts run using the default U.S. Data aggregation scheme)
#### Response
The API response when the analysis is complete will provide a CSV file with detailed environment impact data. There is a 5000 row limit to the amount of data returned.
#### Endpoint
**GET {{api_domain}}api/v1/impact/results/EnvironmentImpactIndustryDetails/{{runId}}**


# Folders
These endpoints allow for the creation and management of folders for organizing projects. The folder id associated with a created folders can be used as part of the Project Post and Put endpoints to assign projects to folders.

## Create Folder (Post)
This endpoint will create a new folder. Include a parent id value in the body to create a folder inside of a previously created folder.
#### Parameters
* Title (in body; required)
* ParentId (int body; optional)
#### Response
An object containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**POST {{api_domain}}api/v1/impact/folder**


## Get Folders (Get)
This endpoint returns all folders created by the user.
#### Parameters
none
#### Response
An object containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**GET {{api_domain}}api/v1/impact/folder**


## Get Folder (Get)
This endpoint returns details for a specific folder.
#### Parameters
* Id (In Url)
#### Response
An object containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**GET {{api_domain}}api/v1/impact/folder/{{folderId}}**


## Get Folder's Folders (Get)
This endpoint returns a list of folders assigned to a specific folder.
#### Parameters
* Id (In Url)
#### Response
An array of objects, each containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**GET {{api_domain}}api/v1/impact/folder/{{folderId}}/folders**


## Get Folder's Projects (Get)
This endpoint returns a list of projects assigned to a specific folder.
#### Parameters
* Id (In Url)
#### Response
An array of objects, each containing the following properties:
* Id
* Title
* AggregationSchemeId
* HouseholdSetId
* IsMrio
* FolderId
* LastImpactRunId
#### Endpoint
**GET {{api_domain}}api/v1/impact/folder/{{folderId}}/projects**


## Update Folder (Put)
This endpoint updates a specific folder. Use this endpoint to update a folder's title or assign a parent folder id.
#### Parameters
* Id (In Url)
* Id (In Body; Required, must match Id in Url)
* Title (Required but can match current title)
* ParentId (Optional; cannot equal id)
#### Response
An array of objects, each containing the following properties:
An object containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**PUT {{api_domain}}api/v1/impact/folder/{{folderId}}**


## Delete Folder (Delete)
Use this endpoint to delete a folder. Note, if the directory contains projects, the projectHandlingType parameter must be passed with one of two possible values (Delete or MoveToRoot).
#### Parameters
* Id (In Url)
* projectHandlingType (required if folder directory contains projects. Pass either "Delete" or "MoveToRoot")
#### Response
Status Code 200 if folder was successfully deleted
#### Endpoint
**DELETE {{api_domain}}api/v1/impact/folder/{{folderId}}**

**DELETE {{api_domain}}api/v1/impact/folder/:folderId?projectHandlingType=Delete**

**DELETE {{api_domain}}api/v1/impact/folder/:folderId?projectHandlingType=MoveToRoot**


## Shared Folders 
The following endpoints allow the user to review folders that have been shared with them.
## Get Shared Folders (Get)
This endpoint returns all folders shared with the user.
#### Parameters
none
#### Response
An object containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**GET {{api_domain}}api/v1/impact/shared-folders**


## Get Shared Folder (Get)
This endpoint returns details for a specific folder.
#### Parameters
* Id (In Url)
#### Response
An object containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**GET {{api_domain}}api/v1/impact/shared-folders/{{folderId}}**


## Get Shared Folder's Folders (Get)
This endpoint returns a list of folders assigned to a specific folder.
#### Parameters
* Id (In Url)
#### Response
An array of objects, each containing the following properties:
* Id
* Title
* Created (date)
* OwnerId
* ParentId
#### Endpoint
**GET {{api_domain}}api/v1/impact/shared-folders/{{folderId}}/folders**


## Get Shared Folder's Projects (Get)
This endpoint returns a list of projects assigned to a specific folder.
#### Parameters
* Id (In Url)
#### Response
An array of objects, each containing the following properties:
* Id
* Title
* AggregationSchemeId
* HouseholdSetId
* IsMrio
* FolderId
* LastImpactRunId
#### Endpoint
**GET {{api_domain}}api/v1/impact/shared-folders/{{folderId}}/projects**


# Appendix
## Code Examples to retrieve tokens

### C# example
```csharp
var options = new RestClientOptions("{{api_domain}}")
{
  MaxTimeout = -1,
};
var client = new RestClient(options);
var request = new RestRequest("/{{env}}/auth", Method.Post);
request.AddHeader("Content-Type", "text/plain");
var body = @"{  ""username"": """",   ""password"": """" }
" + "\n" +
@"";
request.AddParameter("text/plain", body,  ParameterType.RequestBody);
RestResponse response = await client.ExecuteAsync(request);
Console.WriteLine(response.Content);
```

### Java Example
```java
Unirest.setTimeouts(0, 0);
HttpResponse<String> response = Unirest.post("{{api_domain}}{{env}}/auth")
  .header("Content-Type", "text/plain")
  .body("{  \"username\": \"\",   \"password\": \"\" }\r\n")
  .asString();
```

### Node Example
```js
var request = require('request');
var options = {
  'method': 'POST',
  'url': '{{api_domain}}{{env}}/auth',
  'headers': {
    'Content-Type': 'text/plain'
  },
  body: '{  "username": "",   "password": "" }\r\n'

};
request(options, function (error, response) {
  if (error) throw new Error(error);
  console.log(response.body);
});
```

###  Python Example
```python
import http.client

conn = http.client.HTTPSConnection("{{api_domain}}")
payload = "{  \"username\": \"\",   \"password\": \"\" }\r\n"
headers = {
  'Content-Type': 'text/plain'
}
conn.request("POST", "/{{env}}/auth", payload, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

### R Example
```r
library(RCurl)
headers = c(
  "Content-Type" = "text/plain"
)
params = "{  \"username\": \"\",   \"password\": \"\" }\r\n"
res <- postForm("{{api_domain}}{{env}}/auth", .opts=list(postfields = params, httpheader = headers, followlocation = TRUE), style = "httppost")
cat(res)
```