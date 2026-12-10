# PaginatedFilingSearchResultListHistoryWindow

Present when the caller's plan applies a rolling history window and this request reached past its cutoff. Absent for callers with unrestricted history. It means the plan limits how far back this account can see: filings older than the cutoff exist in the FinancialFilings archive. It is never a statement about catalog coverage, and it does not by itself prove that this particular result set lost rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limited** | **bool** |  | [optional] 
**max_history_days** | **int** |  | [optional] 
**data_from** | **date** |  | [optional] 
**cutoff** | **datetime** |  | [optional] 
**detail** | **str** |  | [optional] 

## Example

```python
from financial_reports_generated_client.models.paginated_filing_search_result_list_history_window import PaginatedFilingSearchResultListHistoryWindow

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedFilingSearchResultListHistoryWindow from a JSON string
paginated_filing_search_result_list_history_window_instance = PaginatedFilingSearchResultListHistoryWindow.from_json(json)
# print the JSON string representation of the object
print(PaginatedFilingSearchResultListHistoryWindow.to_json())

# convert the object into a dict
paginated_filing_search_result_list_history_window_dict = paginated_filing_search_result_list_history_window_instance.to_dict()
# create an instance of PaginatedFilingSearchResultListHistoryWindow from a dict
paginated_filing_search_result_list_history_window_from_dict = PaginatedFilingSearchResultListHistoryWindow.from_dict(paginated_filing_search_result_list_history_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


