# SectorKpiHistoryWindow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limited** | **bool** |  | [readonly] 
**max_history_days** | **int** |  | [readonly] 
**data_from** | **date** |  | [readonly] 
**cutoff** | **datetime** |  | [readonly] 
**detail** | **str** |  | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_history_window import SectorKpiHistoryWindow

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiHistoryWindow from a JSON string
sector_kpi_history_window_instance = SectorKpiHistoryWindow.from_json(json)
# print the JSON string representation of the object
print(SectorKpiHistoryWindow.to_json())

# convert the object into a dict
sector_kpi_history_window_dict = sector_kpi_history_window_instance.to_dict()
# create an instance of SectorKpiHistoryWindow from a dict
sector_kpi_history_window_from_dict = SectorKpiHistoryWindow.from_dict(sector_kpi_history_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


