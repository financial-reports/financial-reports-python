# CompaniesFinancialsRetrieve200ResponseDataQuality

Response-level trust-grade summary across all served line items in `periods` (excluding withheld null rows; under `?currency=USD|EUR`, items whose `value` is `null` solely due to `fx_null_reason` with a non-null `original_value` still count under their reading's grade). Always present; use `contains_non_xbrl_estimates`, `lowest_grade` and `warning` to detect legacy non-XBRL (`silver`, `bronze` or `withheld`) estimates without scanning every line item.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grade_counts** | [**CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts**](CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts.md) |  | 
**lowest_grade** | **str** | Lowest &#x60;trust_grade&#x60; present across non-null line items in &#x60;periods&#x60; (worst first: &#x60;withheld&#x60;, &#x60;bronze&#x60;, &#x60;silver&#x60;, &#x60;gold&#x60;, &#x60;platinum&#x60;), or &#x60;null&#x60; when no line item carries a grade. | 
**contains_non_xbrl_estimates** | **bool** | True when &#x60;periods&#x60; contains any non-XBRL graded value (&#x60;gold&#x60;, &#x60;silver&#x60;, &#x60;bronze&#x60; or &#x60;withheld&#x60;); false when all graded values are &#x60;platinum&#x60; XBRL (or no graded values exist). | 
**warning** | **str** | Human-readable warning when &#x60;periods&#x60; includes &#x60;silver&#x60;, &#x60;bronze&#x60; or &#x60;withheld&#x60; non-XBRL estimates; &#x60;null&#x60; when only &#x60;platinum&#x60;, &#x60;gold&#x60; or ungraded rows are served. | 

## Example

```python
from financial_reports_generated_client.models.companies_financials_retrieve200_response_data_quality import CompaniesFinancialsRetrieve200ResponseDataQuality

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesFinancialsRetrieve200ResponseDataQuality from a JSON string
companies_financials_retrieve200_response_data_quality_instance = CompaniesFinancialsRetrieve200ResponseDataQuality.from_json(json)
# print the JSON string representation of the object
print(CompaniesFinancialsRetrieve200ResponseDataQuality.to_json())

# convert the object into a dict
companies_financials_retrieve200_response_data_quality_dict = companies_financials_retrieve200_response_data_quality_instance.to_dict()
# create an instance of CompaniesFinancialsRetrieve200ResponseDataQuality from a dict
companies_financials_retrieve200_response_data_quality_from_dict = CompaniesFinancialsRetrieve200ResponseDataQuality.from_dict(companies_financials_retrieve200_response_data_quality_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


