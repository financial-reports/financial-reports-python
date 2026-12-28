# CompaniesSegmentsRetrieve200ResponseFilters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**axis** | **str** |  | [optional] 
**metric** | **str** |  | [optional] 
**period** | **str** |  | [optional] 
**include** | **str** |  | [optional] 
**as_of** | **str** |  | [optional] 
**include_predecessors** | **bool** | Present, &#x60;true&#x60;, when asked for. | [optional] 

## Example

```python
from financial_reports_generated_client.models.companies_segments_retrieve200_response_filters import CompaniesSegmentsRetrieve200ResponseFilters

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesSegmentsRetrieve200ResponseFilters from a JSON string
companies_segments_retrieve200_response_filters_instance = CompaniesSegmentsRetrieve200ResponseFilters.from_json(json)
# print the JSON string representation of the object
print(CompaniesSegmentsRetrieve200ResponseFilters.to_json())

# convert the object into a dict
companies_segments_retrieve200_response_filters_dict = companies_segments_retrieve200_response_filters_instance.to_dict()
# create an instance of CompaniesSegmentsRetrieve200ResponseFilters from a dict
companies_segments_retrieve200_response_filters_from_dict = CompaniesSegmentsRetrieve200ResponseFilters.from_dict(companies_segments_retrieve200_response_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


