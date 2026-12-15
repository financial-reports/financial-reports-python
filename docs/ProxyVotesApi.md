# financial_reports_generated_client.ProxyVotesApi

All URIs are relative to *https://api.financialreports.eu*

Method | HTTP request | Description
------------- | ------------- | -------------
[**proxy_votes_list**](ProxyVotesApi.md#proxy_votes_list) | **GET** /proxy-votes/ | List Proxy Votes


# **proxy_votes_list**
> PaginatedProxyVoteList proxy_votes_list(countries=countries, cusip=cusip, figi=figi, filer_cik=filer_cik, filer_lei=filer_lei, filing=filing, how_voted=how_voted, include_superseded=include_superseded, is_say_on_pay=is_say_on_pay, isin=isin, management_recommendation=management_recommendation, meeting_date_from=meeting_date_from, meeting_date_to=meeting_date_to, ordering=ordering, page=page, page_size=page_size, regime=regime, release_datetime_from=release_datetime_from, release_datetime_to=release_datetime_to, report_year=report_year, series_id=series_id, subject_company=subject_company, vote_category=vote_category, vote_source=vote_source)

List Proxy Votes

**Cost:** 40 credits per request.

---
Institutional investor proxy voting records as structured rows you can query across filings: one row per vote record on a shareholder meeting ballot item (or one row with empty `how_voted` when a ballot item reports shares on loan with zero shares voted).

Filter by voted issuer (`subject_company`, `isin`, `cusip`, `figi`, `countries`), reporting fund or investment manager (`filer_cik`, `filer_lei`, `series_id`), meeting date range (`meeting_date_from`, `meeting_date_to`), publication date (`release_datetime_from`, `release_datetime_to`), `vote_category`, `how_voted`, `management_recommendation`, `vote_source`, `is_say_on_pay`, `report_year`, or `filing`. Order by `meeting_date` (default `-meeting_date`), `release_datetime`, `shares_voted`, `shares_on_loan`, `vote_record_shares`, or `id` (prefix `-` for descending; nulls sort last).

Important conventions: `management_recommendation` indicates whether the cast vote was `FOR` (with) or `AGAINST` management's recommendation, or `NONE`. When a ballot item carries split votes (`is_split_vote: true`, shared `filing_id` + `ballot_seq`), `shares_voted` and `shares_on_loan` repeat the ballot-item total, so sum `vote_record_shares` rather than `shares_voted` across rows. Rows superseded by a later restatement amendment (`is_superseded`) are excluded by default; pass `include_superseded=true` or filter by `filing` to inspect historical restated filings. Note that hidden non-issuer fund filings are omitted from `GET /filings/`, so read `release_datetime` and `filer_*` fields directly from each row. Coverage: US Form N-PX structured XML filings from July 2024 onwards; values are as reported.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_proxy_vote_list import PaginatedProxyVoteList
from financial_reports_generated_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.financialreports.eu
# See configuration.py for a list of all supported configuration parameters.
configuration = financial_reports_generated_client.Configuration(
    host = "https://api.financialreports.eu"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): CognitoJWT
configuration = financial_reports_generated_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Configure API key authorization: ApiKeyAuth
configuration.api_key['ApiKeyAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKeyAuth'] = 'Bearer'

# Enter a context with an instance of the API client
async with financial_reports_generated_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = financial_reports_generated_client.ProxyVotesApi(api_client)
    countries = 'countries_example' # str | Subject issuer country ISO alpha-2 code(s), comma-separated (e.g. US,DE). (optional)
    cusip = 'cusip_example' # str | Subject issuer CUSIP(s), comma-separated. Case-insensitive. (optional)
    figi = 'figi_example' # str | Subject issuer FIGI(s), comma-separated. Case-insensitive. (optional)
    filer_cik = 'filer_cik_example' # str | Reporting fund or manager CIK(s), comma-separated (e.g. CIK0002012383 or 2012383). (optional)
    filer_lei = 'filer_lei_example' # str | Reporting fund or manager LEI(s), comma-separated. (optional)
    filing = 3.4 # float | Rows of one filing. When set without include_superseded=false, returns rows even if later restated. (optional)
    how_voted = 'how_voted_example' # str | Normalized vote value(s), comma-separated (e.g. FOR,AGAINST,ABSTAIN,WITHHOLD,1_YEAR). (optional)
    include_superseded = True # bool | Include rows superseded by a later restatement amendment (default false, unless `filing` is specified). (optional)
    is_say_on_pay = True # bool | Filter Section 14A say-on-pay vote rows (true/false). (optional)
    isin = 'isin_example' # str | Subject issuer ISIN(s), comma-separated. Case-insensitive. (optional)
    management_recommendation = 'management_recommendation_example' # str | Vote alignment with management recommendation, comma-separated (FOR, AGAINST, NONE). (optional)
    meeting_date_from = '2013-10-20' # date | Meeting on or after (YYYY-MM-DD). (optional)
    meeting_date_to = '2013-10-20' # date | Meeting on or before (YYYY-MM-DD). (optional)
    ordering = 'ordering_example' # str | Which field to use when ordering the results (comma-separated). Allowed fields: `meeting_date`, `release_datetime`, `shares_voted`, `shares_on_loan`, `vote_record_shares`, `id`. Prefix with `-` for descending order (default: `-meeting_date`); null values sort last and ties break by `id` in the same direction. (optional)
    page = 56 # int | A page number within the paginated result set. (optional)
    page_size = 56 # int | Number of results to return per page. (optional)
    regime = 'regime_example' # str | Regime code(s), comma-separated (e.g. US_NPX). (optional)
    release_datetime_from = '2013-10-20T19:20:30+01:00' # datetime | Filing published at or after (YYYY-MM-DDTHH:MM:SSZ). (optional)
    release_datetime_to = '2013-10-20T19:20:30+01:00' # datetime | Filing published at or before (YYYY-MM-DDTHH:MM:SSZ). (optional)
    report_year = 56 # int | Reporting calendar/quarter year declared on the cover page (e.g. 2026). (optional)
    series_id = 'series_id_example' # str | Fund series ID(s), comma-separated (e.g. S000006821). (optional)
    subject_company = 3.4 # float | Resolved voted issuer company ID. (optional)
    vote_category = 'vote_category_example' # str | Standardized vote category name(s), comma-separated; matches any category on the ballot item. (optional)
    vote_source = 'vote_source_example' # str | Proponent source, comma-separated (ISSUER, SHAREHOLDER). (optional)

    try:
        # List Proxy Votes
        api_response = await api_instance.proxy_votes_list(countries=countries, cusip=cusip, figi=figi, filer_cik=filer_cik, filer_lei=filer_lei, filing=filing, how_voted=how_voted, include_superseded=include_superseded, is_say_on_pay=is_say_on_pay, isin=isin, management_recommendation=management_recommendation, meeting_date_from=meeting_date_from, meeting_date_to=meeting_date_to, ordering=ordering, page=page, page_size=page_size, regime=regime, release_datetime_from=release_datetime_from, release_datetime_to=release_datetime_to, report_year=report_year, series_id=series_id, subject_company=subject_company, vote_category=vote_category, vote_source=vote_source)
        print("The response of ProxyVotesApi->proxy_votes_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProxyVotesApi->proxy_votes_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **countries** | **str**| Subject issuer country ISO alpha-2 code(s), comma-separated (e.g. US,DE). | [optional] 
 **cusip** | **str**| Subject issuer CUSIP(s), comma-separated. Case-insensitive. | [optional] 
 **figi** | **str**| Subject issuer FIGI(s), comma-separated. Case-insensitive. | [optional] 
 **filer_cik** | **str**| Reporting fund or manager CIK(s), comma-separated (e.g. CIK0002012383 or 2012383). | [optional] 
 **filer_lei** | **str**| Reporting fund or manager LEI(s), comma-separated. | [optional] 
 **filing** | **float**| Rows of one filing. When set without include_superseded&#x3D;false, returns rows even if later restated. | [optional] 
 **how_voted** | **str**| Normalized vote value(s), comma-separated (e.g. FOR,AGAINST,ABSTAIN,WITHHOLD,1_YEAR). | [optional] 
 **include_superseded** | **bool**| Include rows superseded by a later restatement amendment (default false, unless &#x60;filing&#x60; is specified). | [optional] 
 **is_say_on_pay** | **bool**| Filter Section 14A say-on-pay vote rows (true/false). | [optional] 
 **isin** | **str**| Subject issuer ISIN(s), comma-separated. Case-insensitive. | [optional] 
 **management_recommendation** | **str**| Vote alignment with management recommendation, comma-separated (FOR, AGAINST, NONE). | [optional] 
 **meeting_date_from** | **date**| Meeting on or after (YYYY-MM-DD). | [optional] 
 **meeting_date_to** | **date**| Meeting on or before (YYYY-MM-DD). | [optional] 
 **ordering** | **str**| Which field to use when ordering the results (comma-separated). Allowed fields: &#x60;meeting_date&#x60;, &#x60;release_datetime&#x60;, &#x60;shares_voted&#x60;, &#x60;shares_on_loan&#x60;, &#x60;vote_record_shares&#x60;, &#x60;id&#x60;. Prefix with &#x60;-&#x60; for descending order (default: &#x60;-meeting_date&#x60;); null values sort last and ties break by &#x60;id&#x60; in the same direction. | [optional] 
 **page** | **int**| A page number within the paginated result set. | [optional] 
 **page_size** | **int**| Number of results to return per page. | [optional] 
 **regime** | **str**| Regime code(s), comma-separated (e.g. US_NPX). | [optional] 
 **release_datetime_from** | **datetime**| Filing published at or after (YYYY-MM-DDTHH:MM:SSZ). | [optional] 
 **release_datetime_to** | **datetime**| Filing published at or before (YYYY-MM-DDTHH:MM:SSZ). | [optional] 
 **report_year** | **int**| Reporting calendar/quarter year declared on the cover page (e.g. 2026). | [optional] 
 **series_id** | **str**| Fund series ID(s), comma-separated (e.g. S000006821). | [optional] 
 **subject_company** | **float**| Resolved voted issuer company ID. | [optional] 
 **vote_category** | **str**| Standardized vote category name(s), comma-separated; matches any category on the ballot item. | [optional] 
 **vote_source** | **str**| Proponent source, comma-separated (ISSUER, SHAREHOLDER). | [optional] 

### Return type

[**PaginatedProxyVoteList**](PaginatedProxyVoteList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**400** | Invalid query parameter (for example, an unsupported &#x60;ordering&#x60; field). |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

