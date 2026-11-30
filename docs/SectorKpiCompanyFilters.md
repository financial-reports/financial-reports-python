# SectorKpiCompanyFilters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vertical** | **str** |  | [optional] 
**metrics** | **List[str]** |  | [optional] 
**fiscal_year** | **int** |  | [optional] 
**fiscal_period** | **str** |  | [optional] 
**trust** | **str** |  | 
**as_of** | **str** |  | [optional] 
**include_history** | **bool** |  | 
**include_predecessors** | **bool** |  | [optional] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_company_filters import SectorKpiCompanyFilters

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiCompanyFilters from a JSON string
sector_kpi_company_filters_instance = SectorKpiCompanyFilters.from_json(json)
# print the JSON string representation of the object
print(SectorKpiCompanyFilters.to_json())

# convert the object into a dict
sector_kpi_company_filters_dict = sector_kpi_company_filters_instance.to_dict()
# create an instance of SectorKpiCompanyFilters from a dict
sector_kpi_company_filters_from_dict = SectorKpiCompanyFilters.from_dict(sector_kpi_company_filters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


