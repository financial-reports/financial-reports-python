# ProxyVote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [readonly] 
**filing_id** | **int** |  | [readonly] 
**release_datetime** | **datetime** | When the filing was published. Hidden non-issuer fund filings are omitted from /filings/. | [readonly] 
**seq** | **int** | Position of this vote row within its filing (0-based). | [readonly] 
**ballot_seq** | **int** | Position of the ballot item within its filing (0-based); shared across split-vote rows. | [readonly] 
**regime** | **str** | Rulebook the proxy voting report was filed under. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**form_type_raw** | **str** |  | [readonly] 
**report_type** | **str** | Type of proxy voting report declared on the cover page. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**year_or_quarter** | **str** |  | [readonly] 
**report_year** | **int** |  | [readonly] 
**period_of_report** | **date** |  | [readonly] 
**is_amendment** | **bool** |  | [readonly] 
**amendment_no** | **str** |  | [readonly] 
**amendment_type** | **str** | Amendment kind (&#x60;RESTATEMENT&#x60; replaces earlier rows for the same period; &#x60;NEW PROXY&#x60; adds new rows); empty on original filings. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**is_superseded** | **bool** | True when a later restatement amendment superseded this row. | [readonly] 
**superseded_by_filing_id** | **int** |  | [readonly] 
**filer_cik** | **str** | Canonical filer identifier, e.g. CIK0002012383. | [readonly] 
**filer_lei** | **str** |  | [readonly] 
**filer_name** | **str** |  | [readonly] 
**series_id** | **str** | Fund series identifier within a trust, e.g. S000006821. | [readonly] 
**series_name** | **str** |  | [readonly] 
**series_lei** | **str** |  | [readonly] 
**other_managers** | **object** | Included sub-managers for this row: &#x60;[{serial_no, name, lei, file_number}]&#x60;. | 
**subject_company_id** | **int** | Resolved voted issuer company ID; null when unmatched. | [readonly] 
**subject_company_name** | **str** | Name of the resolved voted issuer company; null when unmatched. | [readonly] 
**issuer_name** | **str** |  | [readonly] 
**cusip** | **str** |  | [readonly] 
**isin** | **str** |  | [readonly] 
**figi** | **str** |  | [readonly] 
**meeting_date** | **date** |  | [readonly] 
**vote_description** | **str** |  | [readonly] 
**vote_category** | **str** | Primary standardized vote category (first entry in &#x60;vote_categories&#x60;). Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**vote_categories** | **List[str]** | All standardized vote categories reported on this ballot item. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**other_vote_description** | **str** |  | [readonly] 
**vote_source** | **str** | Who proposed the matter: &#x60;ISSUER&#x60; or &#x60;SHAREHOLDER&#x60;; empty when omitted. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**vote_source_raw** | **str** |  | [readonly] 
**is_say_on_pay** | **bool** | True when the ballot item carries the Section 14A say-on-pay category. | [readonly] 
**vote_other_info** | **str** |  | [readonly] 
**shares_voted** | **decimal.Decimal** | Total shares voted on this ballot item (repeated across split-vote rows). | [readonly] 
**shares_on_loan** | **decimal.Decimal** | Total shares on loan on this ballot item (repeated across split-vote rows). | [readonly] 
**how_voted** | **str** | Normalized vote cast (&#x60;FOR&#x60;, &#x60;AGAINST&#x60;, &#x60;ABSTAIN&#x60;, &#x60;WITHHOLD&#x60;, &#x60;1_YEAR&#x60;, &#x60;2_YEARS&#x60;, &#x60;3_YEARS&#x60;, &#x60;NOT_VOTED&#x60;, &#x60;OTHER&#x60;); empty when the ballot item carried no vote record (for example zero shares voted with shares on loan). The verbatim reported text is in &#x60;how_voted_raw&#x60;. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**how_voted_raw** | **str** | Verbatim vote text as reported in the filing. | [readonly] 
**vote_record_shares** | **decimal.Decimal** | Shares cast for this vote record (supports split votes per resolution). | [readonly] 
**management_recommendation** | **str** | Whether this vote was cast &#x60;FOR&#x60; (with) or &#x60;AGAINST&#x60; management&#39;s recommendation, or &#x60;NONE&#x60; when management made no recommendation; empty when no vote record is reported. Open list: new values are added as markets are added, so treat an unknown value as valid. | 
**is_split_vote** | **bool** | True when this ballot item carried multiple vote records. | [readonly] 
**extractor** | **str** |  | [readonly] 
**extractor_version** | **int** |  | [readonly] 

## Example

```python
from financial_reports_generated_client.models.proxy_vote import ProxyVote

# TODO update the JSON string below
json = "{}"
# create an instance of ProxyVote from a JSON string
proxy_vote_instance = ProxyVote.from_json(json)
# print the JSON string representation of the object
print(ProxyVote.to_json())

# convert the object into a dict
proxy_vote_dict = proxy_vote_instance.to_dict()
# create an instance of ProxyVote from a dict
proxy_vote_from_dict = ProxyVote.from_dict(proxy_vote_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


