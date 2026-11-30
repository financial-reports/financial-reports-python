# SectorKpiCompanyResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_id** | **int** |  | 
**company_name** | **str** |  | 
**oics_code** | **str** |  | 
**filters** | [**SectorKpiCompanyFilters**](SectorKpiCompanyFilters.md) |  | 
**count** | **int** |  | 
**results** | [**List[SectorKpiValue]**](SectorKpiValue.md) |  | 
**history_window** | [**SectorKpiHistoryWindow**](SectorKpiHistoryWindow.md) | Present when the caller plan applies a rolling history window; omitted for unrestricted history. | [optional] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_company_response import SectorKpiCompanyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiCompanyResponse from a JSON string
sector_kpi_company_response_instance = SectorKpiCompanyResponse.from_json(json)
# print the JSON string representation of the object
print(SectorKpiCompanyResponse.to_json())

# convert the object into a dict
sector_kpi_company_response_dict = sector_kpi_company_response_instance.to_dict()
# create an instance of SectorKpiCompanyResponse from a dict
sector_kpi_company_response_from_dict = SectorKpiCompanyResponse.from_dict(sector_kpi_company_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


