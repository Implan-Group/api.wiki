# Getting Started

To help you get started with using the Impact API, this section will provide a quick overview of a workflow with links to relevant topics.

## Process

1. Get [[Authenticated|Authentication]] to the API.
2. Identify the Data Year and [[Datasets]] you will be using. Resolve them from the API rather than hardcoding them, because the defaults move when IMPLAN publishes new data:
	- United States: the Industry Set with `isDefault` true in [[Get Industry Sets]]; its `defaultAggregationSchemeId` is the [[Aggregation Scheme|Aggregation Schemes]]; that scheme's Dataset with `isDefault` true in [[Dataset by Aggregation Scheme]]; and the first of the scheme's `householdSetIds` as the Household Set.
	- Canada and International: the Aggregation Scheme whose `mapCode` is `CAN` or `INTL`, whose description contains `Unaggregated`, and whose `industrySetId` is highest; then its default Dataset.
3. Find the [[Regions]] that you will be using.
4. Choose the [[Industry|Industries]] that you will be using for [[Events]]. Industry codes differ between Industry Sets (Full-service restaurants is 491 in the 528 set and 509 in the 546 set), so look the industry up by its description in the scheme you resolved.
5. Create a [[Project|Projects]].
6. Add [[Events]] to it.
7. Add [[Groups]] that associate the Events with particular Regions.
8. Run the [[Impact|Impacts]]. Depending on the number of Events and Groups, this can take a few minutes.
9. Poll for the [[Impact Status|Get Impact Status]] until the analysis is `Complete`. `Error` and `UserCancelled` are terminal, so stop polling on either.
10. Export the [[Impact Results]].
