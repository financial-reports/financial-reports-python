# SectorKpiInvariantSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [readonly] 
**description** | **str** |  | [readonly] 
**severity** | **str** |  | [readonly] 
**requires** | **List[str]** |  | [readonly] 
**expr** | **str** |  | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_invariant_summary import SectorKpiInvariantSummary

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiInvariantSummary from a JSON string
sector_kpi_invariant_summary_instance = SectorKpiInvariantSummary.from_json(json)
# print the JSON string representation of the object
print(SectorKpiInvariantSummary.to_json())

# convert the object into a dict
sector_kpi_invariant_summary_dict = sector_kpi_invariant_summary_instance.to_dict()
# create an instance of SectorKpiInvariantSummary from a dict
sector_kpi_invariant_summary_from_dict = SectorKpiInvariantSummary.from_dict(sector_kpi_invariant_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


