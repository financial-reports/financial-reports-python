# CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts

Count of served line items in `periods` by `trust_grade` (plus `ungraded`; items nulled solely by `fx_null_reason` remain counted).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platinum** | **int** |  | 
**gold** | **int** |  | 
**silver** | **int** |  | 
**bronze** | **int** |  | 
**withheld** | **int** |  | 
**ungraded** | **int** |  | 

## Example

```python
from financial_reports_generated_client.models.companies_financials_retrieve200_response_data_quality_grade_counts import CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts from a JSON string
companies_financials_retrieve200_response_data_quality_grade_counts_instance = CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts.from_json(json)
# print the JSON string representation of the object
print(CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts.to_json())

# convert the object into a dict
companies_financials_retrieve200_response_data_quality_grade_counts_dict = companies_financials_retrieve200_response_data_quality_grade_counts_instance.to_dict()
# create an instance of CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts from a dict
companies_financials_retrieve200_response_data_quality_grade_counts_from_dict = CompaniesFinancialsRetrieve200ResponseDataQualityGradeCounts.from_dict(companies_financials_retrieve200_response_data_quality_grade_counts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


