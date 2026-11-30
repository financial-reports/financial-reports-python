# SectorKpiVerticalListResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of active Layer 1 OICS Sector KPI verticals. | 
**verticals** | [**List[SectorKpiVerticalSummary]**](SectorKpiVerticalSummary.md) | Active vertical catalogs with OICS class bindings, sub-profiles, KPI definitions, units, qualifiers, and invariants. | 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_vertical_list_response import SectorKpiVerticalListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiVerticalListResponse from a JSON string
sector_kpi_vertical_list_response_instance = SectorKpiVerticalListResponse.from_json(json)
# print the JSON string representation of the object
print(SectorKpiVerticalListResponse.to_json())

# convert the object into a dict
sector_kpi_vertical_list_response_dict = sector_kpi_vertical_list_response_instance.to_dict()
# create an instance of SectorKpiVerticalListResponse from a dict
sector_kpi_vertical_list_response_from_dict = SectorKpiVerticalListResponse.from_dict(sector_kpi_vertical_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


