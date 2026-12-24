# CompanyMinimal


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Permanent FinancialFilings company ID, stable across name, ticker, and ISIN changes. If a duplicate record is merged, GET /companies/{id}/ continues to return HTTP 200 with &#x60;is_merged: true&#x60; and &#x60;merged_into&#x60; pointing to the canonical company; use GET /companies/merges/ to reconcile merges. | [readonly] 
**name** | **str** | Company name. | [readonly] 
**tagline** | **str** | A short, one-liner describing the company&#39;s value proposition. | [readonly] 
**isins** | **List[str]** | Primary ISIN(s) for the company. Use the company detail endpoint for the full list. | [readonly] 
**lei** | **str** | Legal Entity Identifier (ISO 17442). | [readonly] 
**sub_industry_code** | **str** | ISIC classification code classifying the company. | [readonly] 
**oics_code** | **str** | The company&#39;s primary OICS class code (OICS v0.4; codes can still change before v1.0), e.g. &#x60;TC.SC.SEM.CHP&#x60;. Null when the company has no class under the current OICS version, including entity types that carry none (funds, shells, financing vehicles). The full label is the &#x60;oics&#x60; object on the full company representation. | [readonly] 
**country_code** | **str** | ISO 3166-1 alpha-2 country code of the company&#39;s home listing market, which can differ from where it is incorporated or headquartered. | [readonly] 
**date_public** | **date** | Date this company record was last updated on the FinancialFilings platform. This is not the IPO or listing date: that is &#x60;date_ipo&#x60; on &#x60;GET /companies/{id}/&#x60;. With &#x60;id&#x60;, it is the &#x60;date_public_cursor&#x60; of an incremental company sync. | [readonly] 
**is_sec_manager** | **bool** | True when this record is a non-issuer SEC institutional filer (Form 13F investment manager or Form N-PX registered fund) surfaced via explicit search, CIK, company detail, or filing lookup rather than a directory corporate issuer. These records hold SEC institutional filings (13F-HR, 13F-NT, N-PX) and no standardized financial statements. Public operating companies that also file Form 13F return false. | [readonly] 

## Example

```python
from financial_reports_generated_client.models.company_minimal import CompanyMinimal

# TODO update the JSON string below
json = "{}"
# create an instance of CompanyMinimal from a JSON string
company_minimal_instance = CompanyMinimal.from_json(json)
# print the JSON string representation of the object
print(CompanyMinimal.to_json())

# convert the object into a dict
company_minimal_dict = company_minimal_instance.to_dict()
# create an instance of CompanyMinimal from a dict
company_minimal_from_dict = CompanyMinimal.from_dict(company_minimal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


