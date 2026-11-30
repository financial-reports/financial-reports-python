# PaginatedSectorKpiScreenRowList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Total matching results. Exact for cheap queries, an estimate on broad or expensive ones, which can be far too low: &#x60;count_is_estimate&#x60; says which. Do not use it to decide when to stop: follow &#x60;next&#x60; until it is null. | 
**next** | **str** |  | [optional] 
**previous** | **str** |  | [optional] 
**results** | [**List[SectorKpiScreenRow]**](SectorKpiScreenRow.md) |  | 
**count_is_estimate** | **bool** | True when &#x60;count&#x60; is an estimate rather than an exact count. An estimate can be off by a factor of ten or more. For an exact count, narrow the query (a shorter release_datetime window, fewer types or countries) until this is false, then add up the parts. | [optional] 
**history_window** | [**PaginatedFilingSearchResultListHistoryWindow**](PaginatedFilingSearchResultListHistoryWindow.md) |  | [optional] 

## Example

```python
from financial_reports_generated_client.models.paginated_sector_kpi_screen_row_list import PaginatedSectorKpiScreenRowList

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedSectorKpiScreenRowList from a JSON string
paginated_sector_kpi_screen_row_list_instance = PaginatedSectorKpiScreenRowList.from_json(json)
# print the JSON string representation of the object
print(PaginatedSectorKpiScreenRowList.to_json())

# convert the object into a dict
paginated_sector_kpi_screen_row_list_dict = paginated_sector_kpi_screen_row_list_instance.to_dict()
# create an instance of PaginatedSectorKpiScreenRowList from a dict
paginated_sector_kpi_screen_row_list_from_dict = PaginatedSectorKpiScreenRowList.from_dict(paginated_sector_kpi_screen_row_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


