# CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx

Present only when `?currency=USD` or `?currency=EUR` is supplied. Records the exact IAS 21 / ASC 830 translation rate, date/window, observed business day count, and central-bank source used for this statement (or `null_reason` when conversion failed closed).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_currency** | **str** |  | 
**target_currency** | **str** |  | 
**method** | **str** |  | 
**rate** | **decimal.Decimal** |  | 
**rate_date** | **date** |  | 
**window_start** | **date** |  | 
**window_end** | **date** |  | 
**observed_days** | **int** |  | 
**source** | **str** |  | 
**null_reason** | **str** |  | 

## Example

```python
from financial_reports_generated_client.models.companies_financials_retrieve200_response_periods_inner_statements_inner_fx import CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx from a JSON string
companies_financials_retrieve200_response_periods_inner_statements_inner_fx_instance = CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx.from_json(json)
# print the JSON string representation of the object
print(CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx.to_json())

# convert the object into a dict
companies_financials_retrieve200_response_periods_inner_statements_inner_fx_dict = companies_financials_retrieve200_response_periods_inner_statements_inner_fx_instance.to_dict()
# create an instance of CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx from a dict
companies_financials_retrieve200_response_periods_inner_statements_inner_fx_from_dict = CompaniesFinancialsRetrieve200ResponsePeriodsInnerStatementsInnerFx.from_dict(companies_financials_retrieve200_response_periods_inner_statements_inner_fx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


