# CompaniesFinancialsRetrieve200ResponseReportingCurrency

Present only with `?currency=USD|EUR`: the company's original reporting currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**symbol** | **str** |  | [optional] 

## Example

```python
from financial_reports_generated_client.models.companies_financials_retrieve200_response_reporting_currency import CompaniesFinancialsRetrieve200ResponseReportingCurrency

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesFinancialsRetrieve200ResponseReportingCurrency from a JSON string
companies_financials_retrieve200_response_reporting_currency_instance = CompaniesFinancialsRetrieve200ResponseReportingCurrency.from_json(json)
# print the JSON string representation of the object
print(CompaniesFinancialsRetrieve200ResponseReportingCurrency.to_json())

# convert the object into a dict
companies_financials_retrieve200_response_reporting_currency_dict = companies_financials_retrieve200_response_reporting_currency_instance.to_dict()
# create an instance of CompaniesFinancialsRetrieve200ResponseReportingCurrency from a dict
companies_financials_retrieve200_response_reporting_currency_from_dict = CompaniesFinancialsRetrieve200ResponseReportingCurrency.from_dict(companies_financials_retrieve200_response_reporting_currency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


