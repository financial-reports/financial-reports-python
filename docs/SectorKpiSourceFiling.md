# SectorKpiSourceFiling


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Source filing identifier; join to GET /filings/{id}/. | [readonly] 
**filing_type** | **str** | Normalized filing type code (e.g. 10-K, 10-K-ESEF, AR, ER). | [readonly] 
**release_datetime** | **datetime** | UTC publication timestamp of the source filing. | [readonly] 
**document_url** | **str** | Hosted document download URL. | [readonly] 
**viewer_url** | **str** | FinancialFilings web viewer URL. | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_source_filing import SectorKpiSourceFiling

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiSourceFiling from a JSON string
sector_kpi_source_filing_instance = SectorKpiSourceFiling.from_json(json)
# print the JSON string representation of the object
print(SectorKpiSourceFiling.to_json())

# convert the object into a dict
sector_kpi_source_filing_dict = sector_kpi_source_filing_instance.to_dict()
# create an instance of SectorKpiSourceFiling from a dict
sector_kpi_source_filing_from_dict = SectorKpiSourceFiling.from_dict(sector_kpi_source_filing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


