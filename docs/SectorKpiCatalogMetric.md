# SectorKpiCatalogMetric


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Canonical operational KPI identifier from the vertical catalog. Open list: new values are added as catalogs expand, so treat an unknown value as valid. | [readonly] 
**name** | **str** |  | [readonly] 
**category** | **str** |  | [readonly] 
**importance** | **str** |  | [readonly] 
**disclosure_grade** | **str** |  | [readonly] 
**period_type** | **str** | Temporal measurement semantics: duration, instant, or ratio. | [readonly] 
**aggregation** | **str** |  | [readonly] 
**canonical_unit** | **str** | SI-canonical unit defined by the vertical catalog. Open list: new values are added as catalogs expand, so treat an unknown value as valid. | [readonly] 
**accepted_units** | **Dict[str, float]** |  | [readonly] 
**accepted_scales** | **List[str]** |  | [readonly] 
**sign_convention** | **str** |  | [readonly] 
**plausible_range** | **List[float]** |  | [readonly] 
**sub_profiles** | **List[str]** |  | [readonly] 
**qualifiers** | **Dict[str, List[str]]** | Optional served qualifier keys. Lists give known values. An empty list denotes free text. | [readonly] 
**default_screen_qualifiers** | **Dict[str, str]** | When both insurance ROE peer selection and exclusions are enabled, omitted equity, earnings and annualization keys default to these values in every ROE screen scope. For airlines, defaults apply on consolidated /screen/ when the caller omits those qualifier keys (for example revenue_scope&#x3D;passenger_incl_ancillary and ancillary_revenue_basis&#x3D;included_asc606_ifrs15 on airlines PRASK and passenger yield to require exact positive basis pairs and prevent mixed-basis rankings). | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_catalog_metric import SectorKpiCatalogMetric

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiCatalogMetric from a JSON string
sector_kpi_catalog_metric_instance = SectorKpiCatalogMetric.from_json(json)
# print the JSON string representation of the object
print(SectorKpiCatalogMetric.to_json())

# convert the object into a dict
sector_kpi_catalog_metric_dict = sector_kpi_catalog_metric_instance.to_dict()
# create an instance of SectorKpiCatalogMetric from a dict
sector_kpi_catalog_metric_from_dict = SectorKpiCatalogMetric.from_dict(sector_kpi_catalog_metric_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


