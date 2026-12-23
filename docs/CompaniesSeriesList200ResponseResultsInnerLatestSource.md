# CompaniesSeriesList200ResponseResultsInnerLatestSource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filing_id** | **int** |  | 
**facts_filing_id** | **int** | Present when the facts were resolved from a structured companion filing: that companion&#39;s filing ID. | [optional] 
**resolved_via_companion** | **bool** | Present and true when the facts were resolved from a structured companion filing rather than directly from the requested filing. | [optional] 
**ref** | **str** | Where in the document the value is. | [optional] 

## Example

```python
from financial_reports_generated_client.models.companies_series_list200_response_results_inner_latest_source import CompaniesSeriesList200ResponseResultsInnerLatestSource

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesSeriesList200ResponseResultsInnerLatestSource from a JSON string
companies_series_list200_response_results_inner_latest_source_instance = CompaniesSeriesList200ResponseResultsInnerLatestSource.from_json(json)
# print the JSON string representation of the object
print(CompaniesSeriesList200ResponseResultsInnerLatestSource.to_json())

# convert the object into a dict
companies_series_list200_response_results_inner_latest_source_dict = companies_series_list200_response_results_inner_latest_source_instance.to_dict()
# create an instance of CompaniesSeriesList200ResponseResultsInnerLatestSource from a dict
companies_series_list200_response_results_inner_latest_source_from_dict = CompaniesSeriesList200ResponseResultsInnerLatestSource.from_dict(companies_series_list200_response_results_inner_latest_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


