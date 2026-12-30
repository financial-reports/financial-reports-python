# SectorKpiVerticalSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vertical_id** | **str** | Layer 1 OICS vertical catalog identifier. Open list: new values are added as catalogs expand, so treat an unknown value as valid. | [readonly] 
**name** | **str** |  | [readonly] 
**version** | **str** |  | [readonly] 
**tier** | **str** |  | [readonly] 
**oics_classes** | **List[str]** |  | [readonly] 
**preferred_doc_types** | **List[str]** |  | [readonly] 
**sub_profiles** | [**List[SectorKpiSubProfileSummary]**](SectorKpiSubProfileSummary.md) |  | [readonly] 
**kpi_count** | **int** |  | [readonly] 
**trust_filters** | **List[str]** | Use gold_plus (default) for gold and platinum. On v2, platinum is deprecated because refinery AI imports are capped at gold. The strict filter still returns rows graded platinum by Web invariant checks, if present. Withheld rows are never served. | [readonly] 
**deprecated_trust_filters** | **List[str]** | Accepted for compatibility. Avoid in new integrations. | [readonly] 
**invariant_count** | **int** |  | [readonly] 
**kpis** | [**List[SectorKpiCatalogMetric]**](SectorKpiCatalogMetric.md) |  | [readonly] 
**invariants** | [**List[SectorKpiInvariantSummary]**](SectorKpiInvariantSummary.md) |  | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_vertical_summary import SectorKpiVerticalSummary

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiVerticalSummary from a JSON string
sector_kpi_vertical_summary_instance = SectorKpiVerticalSummary.from_json(json)
# print the JSON string representation of the object
print(SectorKpiVerticalSummary.to_json())

# convert the object into a dict
sector_kpi_vertical_summary_dict = sector_kpi_vertical_summary_instance.to_dict()
# create an instance of SectorKpiVerticalSummary from a dict
sector_kpi_vertical_summary_from_dict = SectorKpiVerticalSummary.from_dict(sector_kpi_vertical_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


