# SectorKpiSubProfileSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [readonly] 
**description** | **str** |  | [readonly] 
**default** | **bool** |  | [readonly] 
**skip_extraction** | **bool** |  | [readonly] 
**oics_classes** | **List[str]** |  | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_sub_profile_summary import SectorKpiSubProfileSummary

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiSubProfileSummary from a JSON string
sector_kpi_sub_profile_summary_instance = SectorKpiSubProfileSummary.from_json(json)
# print the JSON string representation of the object
print(SectorKpiSubProfileSummary.to_json())

# convert the object into a dict
sector_kpi_sub_profile_summary_dict = sector_kpi_sub_profile_summary_instance.to_dict()
# create an instance of SectorKpiSubProfileSummary from a dict
sector_kpi_sub_profile_summary_from_dict = SectorKpiSubProfileSummary.from_dict(sector_kpi_sub_profile_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


