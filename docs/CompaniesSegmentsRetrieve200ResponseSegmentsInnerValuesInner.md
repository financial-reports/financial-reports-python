# CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | **str** |  | 
**period** | **str** | &#x60;FY&#x60;, &#x60;9M&#x60;, &#x60;H&#x60; or &#x60;Q&#x60; by the period&#39;s length; &#x60;null&#x60; for a balance (assets) or an unusual length. | 
**period_start** | **date** |  | 
**period_end** | **date** |  | 
**value** | **decimal.Decimal** |  | 
**currency** | **str** |  | 
**concept** | **str** | The XBRL concept the filer tagged the figure with. | 
**member** | **str** | The XBRL axis member the filer tagged the figure with. | 
**source_filing** | [**CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInnerSourceFiling**](CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInnerSourceFiling.md) |  | 
**metric_namespace** | **str** |  | [optional] 
**temporal_basis** | **str** |  | [optional] 
**accounting_perimeter** | **str** |  | [optional] 
**revision_status** | **str** |  | [optional] 
**canonical_metric_id** | **str** |  | [optional] 
**canonical_unit** | **str** |  | [optional] 
**as_reported_label** | **str** |  | [optional] 
**entity_label** | **str** |  | [optional] 
**entity_key** | **str** |  | [optional] 
**entity_level** | **str** |  | [optional] 
**entity_path** | **Dict[str, Optional[str]]** |  | [optional] 
**geo_scope** | **str** |  | [optional] 
**geo_label** | **str** |  | [optional] 
**basis_attributes** | **Dict[str, str]** |  | [optional] 
**basis_qualifiers** | **Dict[str, str]** |  | [optional] 
**locator** | **Dict[str, Optional[object]]** |  | [optional] 
**locator_uid** | **str** |  | [optional] 
**page_number** | **int** |  | [optional] 
**source_document_path** | **str** |  | [optional] 
**source_channel** | **str** |  | [optional] 
**entity_label_source** | **str** |  | [optional] 
**geo_label_source** | **str** |  | [optional] 
**metric_label_source** | **str** |  | [optional] 
**raw_value_text** | **str** |  | [optional] 
**comparability_tier** | **str** |  | [optional] 
**prior_filing_id** | **int** |  | [optional] 
**original_filing_id** | **int** |  | [optional] 
**prior_canonical_value** | **str** |  | [optional] 
**original_canonical_value** | **str** |  | [optional] 

## Example

```python
from financial_reports_generated_client.models.companies_segments_retrieve200_response_segments_inner_values_inner import CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner from a JSON string
companies_segments_retrieve200_response_segments_inner_values_inner_instance = CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner.from_json(json)
# print the JSON string representation of the object
print(CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner.to_json())

# convert the object into a dict
companies_segments_retrieve200_response_segments_inner_values_inner_dict = companies_segments_retrieve200_response_segments_inner_values_inner_instance.to_dict()
# create an instance of CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner from a dict
companies_segments_retrieve200_response_segments_inner_values_inner_from_dict = CompaniesSegmentsRetrieve200ResponseSegmentsInnerValuesInner.from_dict(companies_segments_retrieve200_response_segments_inner_values_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


