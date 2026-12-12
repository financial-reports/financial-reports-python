# CompanyGoingConcern

Going-concern status from the company's most recent evaluated annual or interim report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**doubt** | **bool** | True when the company&#39;s latest evaluated report carries a genuine going-concern warning; False when clean. | [readonly] 
**status** | **str** | Structured going-concern classification of the latest evaluated report: &#x60;none&#x60; (evaluated, no warning), &#x60;material_uncertainty&#x60; (IFRS/ISA 570 material uncertainty or local-GAAP equivalent), &#x60;substantial_doubt&#x60; (US GAAP ASC 205-40 substantial doubt), or &#x60;non_going_concern_basis&#x60; (liquidation or break-up basis). New values may be added. | [readonly] 
**source** | **str** | Who flagged the going-concern warning on the latest evaluated report: &#x60;auditor&#x60;, &#x60;management&#x60;, or &#x60;both&#x60;. Null when &#x60;status&#x60; is &#x60;none&#x60; or the source was not stated. New values may be added. | [readonly] 
**evidence_quote** | **str** | Concise verbatim passage from the latest evaluated report proving the going-concern warning (in the document&#39;s original language). Null when &#x60;status&#x60; is &#x60;none&#x60;. | [readonly] 
**filing_id** | **int** | ID of the evaluated filing this going-concern status comes from. | [readonly] 
**filing_type** | **str** | Filing type code of the evaluated filing (e.g. &#x60;10-K&#x60;, &#x60;10-K-ESEF&#x60;, &#x60;IR&#x60;, &#x60;AR&#x60;). | [readonly] 
**release_datetime** | **datetime** | Release timestamp of the evaluated filing (ISO 8601, UTC). | [readonly] 
**checked_at** | **datetime** | When the going-concern classification was recorded (ISO 8601, UTC). | [readonly] 

## Example

```python
from financial_reports_generated_client.models.company_going_concern import CompanyGoingConcern

# TODO update the JSON string below
json = "{}"
# create an instance of CompanyGoingConcern from a JSON string
company_going_concern_instance = CompanyGoingConcern.from_json(json)
# print the JSON string representation of the object
print(CompanyGoingConcern.to_json())

# convert the object into a dict
company_going_concern_dict = company_going_concern_instance.to_dict()
# create an instance of CompanyGoingConcern from a dict
company_going_concern_from_dict = CompanyGoingConcern.from_dict(company_going_concern_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


