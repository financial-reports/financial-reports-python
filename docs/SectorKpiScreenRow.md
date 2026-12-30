# SectorKpiScreenRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [readonly] 
**vertical_id** | **str** | Layer 1 OICS vertical catalog identifier. Open list: new values are added as catalogs expand, so treat an unknown value as valid. | [readonly] 
**metric_id** | **str** | Canonical operational KPI identifier from the vertical catalog. Open list: new values are added as catalogs expand, so treat an unknown value as valid. | [readonly] 
**period_type** | **str** | Temporal measurement semantics: duration, instant, or ratio. | [readonly] 
**period_start** | **date** |  | [readonly] 
**period_end** | **date** |  | [readonly] 
**period_label** | **str** | Normalized period label (e.g. FY2025, Q3 2026). | [readonly] 
**fiscal_year** | **int** |  | [readonly] 
**fiscal_period** | **str** | Fiscal period code (FY, Q1, Q2, Q3, Q4, H1, H2, 9M), or null when not applicable. | [readonly] 
**canonical_value** | **decimal.Decimal** | Exact unrounded decimal value serialized as a string to preserve precision. | [readonly] 
**canonical_unit** | **str** | SI-canonical unit defined by the vertical catalog. Open list: new values are added as catalogs expand, so treat an unknown value as valid. | [readonly] 
**raw_value** | **decimal.Decimal** | Exact unrounded decimal value serialized as a string to preserve precision. | [readonly] 
**raw_value_text** | **str** | Exact printed numeric token from the filing. | [readonly] 
**raw_unit** | **str** | Unit printed in the filing before SI conversion. | [readonly] 
**raw_scale** | **str** | Reporting scale printed in the filing before canonical normalization. | [readonly] 
**currency** | **str** | ISO 4217 currency code for monetary or unit-economics metrics; empty for physical counts. | [readonly] 
**source_scope_label** | **str** | Scope label stored on the winning observation before case or group normalization. | [readonly] 
**comparability_tier** | [**ComparabilityTierEnum**](ComparabilityTierEnum.md) | ADR 0107 comparison basis. Null when the source has no tier.  * &#x60;standard_exact&#x60; - standard_exact * &#x60;standard_basis_tagged&#x60; - standard_basis_tagged * &#x60;as_reported_only&#x60; - as_reported_only | [readonly] 
**qualifiers** | **Dict[str, Optional[object]]** | Structured scope qualifiers (e.g. fuel_basis, jv_scope, ownership). | [readonly] 
**qualifiers_hash** | **str** | Deterministic 16-char hash of normalized qualifiers, or empty string when unqualified. | [readonly] 
**trust_tier** | **str** | Assigned quality tier (gold or platinum). Refinery v2 AI imports are capped at gold. | [readonly] 
**invariant_status** | **str** | Cross-metric invariant evaluation outcome: pass, warn, fail, or na. | [readonly] 
**verbatim_quote** | **str** | Verbatim quote from the filing markdown supporting this value. | [readonly] 
**as_reported_label** | **str** | Exact metric label printed in the source filing when captured by v2 provenance. | [readonly] 
**basis_provenance** | **Dict[str, object]** | Structured label and basis provenance captured for this observation when available. | [readonly] 
**page_number** | **int** | 1-based source document page number when available. | [readonly] 
**line_number** | **int** | 1-based line number in processed filing markdown. | [readonly] 
**sub_profile** | **str** | Issuer business profile verified against the current OICS classification for v2. | [readonly] 
**catalog_version** | **str** | Version of the vertical YAML catalog used. | [readonly] 
**company_id** | **int** | Company ID of the source filing. | [readonly] 
**filing_id** | **int** | Source filing ID; join to GET /filings/{filing_id}/. | [readonly] 
**filing_type** | **str** | Normalized filing type code of the source filing. | [readonly] 
**release_datetime** | **datetime** | UTC publication timestamp used for point-in-time filtering. | [readonly] 
**source_filing** | [**SectorKpiSourceFiling**](SectorKpiSourceFiling.md) | Source filing metadata and platform links. | [readonly] 
**company_name** | **str** | Issuer legal name. | [readonly] 
**country_code** | **str** | Home listing market ISO 3166-1 alpha-2 country code (country of primary listing). | [readonly] 
**oics_code** | **str** | Issuer primary OICS class code under the active taxonomy. | [readonly] 

## Example

```python
from financial_reports_generated_client.models.sector_kpi_screen_row import SectorKpiScreenRow

# TODO update the JSON string below
json = "{}"
# create an instance of SectorKpiScreenRow from a JSON string
sector_kpi_screen_row_instance = SectorKpiScreenRow.from_json(json)
# print the JSON string representation of the object
print(SectorKpiScreenRow.to_json())

# convert the object into a dict
sector_kpi_screen_row_dict = sector_kpi_screen_row_instance.to_dict()
# create an instance of SectorKpiScreenRow from a dict
sector_kpi_screen_row_from_dict = SectorKpiScreenRow.from_dict(sector_kpi_screen_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


