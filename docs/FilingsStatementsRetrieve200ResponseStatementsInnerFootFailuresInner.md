# FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**concept** | **str** |  | 
**dims** | **Dict[str, str]** |  | [optional] 
**period_index** | **int** |  | 
**actual** | **decimal.Decimal** |  | 
**expected** | **decimal.Decimal** |  | 
**diff** | **decimal.Decimal** |  | 
**tolerance** | **decimal.Decimal** |  | 
**pinpointed** | **bool** |  | [optional] 
**withheld** | **bool** |  | [optional] 

## Example

```python
from financial_reports_generated_client.models.filings_statements_retrieve200_response_statements_inner_foot_failures_inner import FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner

# TODO update the JSON string below
json = "{}"
# create an instance of FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner from a JSON string
filings_statements_retrieve200_response_statements_inner_foot_failures_inner_instance = FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner.from_json(json)
# print the JSON string representation of the object
print(FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner.to_json())

# convert the object into a dict
filings_statements_retrieve200_response_statements_inner_foot_failures_inner_dict = filings_statements_retrieve200_response_statements_inner_foot_failures_inner_instance.to_dict()
# create an instance of FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner from a dict
filings_statements_retrieve200_response_statements_inner_foot_failures_inner_from_dict = FilingsStatementsRetrieve200ResponseStatementsInnerFootFailuresInner.from_dict(filings_statements_retrieve200_response_statements_inner_foot_failures_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


