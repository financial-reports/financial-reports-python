# CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx

Present only when `?currency=USD` or `?currency=EUR` is supplied. Convenience summary of the period's Balance Sheet closing spot rate and Income/Cash Flow period-average rate when statements in the period share a single source currency; authoritative per-statement details live on each statement's `fx` object.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_currency** | **str** |  | 
**source_currency** | **str** |  | 
**bs_rate** | **decimal.Decimal** |  | 
**bs_rate_date** | **date** |  | 
**flow_rate** | **decimal.Decimal** |  | 
**flow_window_start** | **date** |  | 
**flow_window_end** | **date** |  | 
**fx_source** | **str** |  | 

## Example

```python
from financial_reports_generated_client.models.companies_financials_retrieve200_response_periods_inner_fx import CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx from a JSON string
companies_financials_retrieve200_response_periods_inner_fx_instance = CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx.from_json(json)
# print the JSON string representation of the object
print(CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx.to_json())

# convert the object into a dict
companies_financials_retrieve200_response_periods_inner_fx_dict = companies_financials_retrieve200_response_periods_inner_fx_instance.to_dict()
# create an instance of CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx from a dict
companies_financials_retrieve200_response_periods_inner_fx_from_dict = CompaniesFinancialsRetrieve200ResponsePeriodsInnerFx.from_dict(companies_financials_retrieve200_response_periods_inner_fx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


