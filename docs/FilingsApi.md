# financial_reports_generated_client.FilingsApi

All URIs are relative to *https://api.financialreports.eu*

Method | HTTP request | Description
------------- | ------------- | -------------
[**filings_document_retrieve**](FilingsApi.md#filings_document_retrieve) | **GET** /filings/{id}/document/ | Retrieve Filing Document
[**filings_facts_retrieve**](FilingsApi.md#filings_facts_retrieve) | **GET** /filings/{id}/facts/ | List Filing Facts (As Reported)
[**filings_history_retrieve**](FilingsApi.md#filings_history_retrieve) | **GET** /filings/{id}/history/ | Retrieve Filing History (Audit Trail)
[**filings_list**](FilingsApi.md#filings_list) | **GET** /filings/ | List Filings
[**filings_markdown_outline_retrieve**](FilingsApi.md#filings_markdown_outline_retrieve) | **GET** /filings/{id}/markdown/outline/ | Outline of a Filing&#39;s Markdown
[**filings_markdown_retrieve**](FilingsApi.md#filings_markdown_retrieve) | **GET** /filings/{id}/markdown/ | Retrieve Filing Markdown
[**filings_markdown_search_create**](FilingsApi.md#filings_markdown_search_create) | **POST** /filings/markdown/search/ | Search Many Filings at Once
[**filings_markdown_search_retrieve**](FilingsApi.md#filings_markdown_search_retrieve) | **GET** /filings/{id}/markdown/search/ | Search Within a Filing&#39;s Markdown
[**filings_removed_list**](FilingsApi.md#filings_removed_list) | **GET** /filings/removed/ | List Removed Filings
[**filings_retrieve**](FilingsApi.md#filings_retrieve) | **GET** /filings/{id}/ | Retrieve Filing Details
[**filings_search_list**](FilingsApi.md#filings_search_list) | **GET** /filings/search/ | Search Filing Text Across All Filings
[**filings_search_saved_create**](FilingsApi.md#filings_search_saved_create) | **POST** /filings/search/saved/ | Create Saved Search
[**filings_search_saved_destroy**](FilingsApi.md#filings_search_saved_destroy) | **DELETE** /filings/search/saved/{id}/ | Delete Saved Search
[**filings_search_saved_list**](FilingsApi.md#filings_search_saved_list) | **GET** /filings/search/saved/ | List Saved Searches
[**filings_search_saved_new_create**](FilingsApi.md#filings_search_saved_new_create) | **POST** /filings/search/saved/{id}/new/ | Pull New Saved Search Hits
[**filings_search_saved_partial_update**](FilingsApi.md#filings_search_saved_partial_update) | **PATCH** /filings/search/saved/{id}/ | Partially Update Saved Search
[**filings_search_saved_preview_create**](FilingsApi.md#filings_search_saved_preview_create) | **POST** /filings/search/saved/{id}/preview/ | Preview Saved Search
[**filings_search_saved_retrieve**](FilingsApi.md#filings_search_saved_retrieve) | **GET** /filings/search/saved/{id}/ | Retrieve Saved Search
[**filings_search_saved_update**](FilingsApi.md#filings_search_saved_update) | **PUT** /filings/search/saved/{id}/ | Update Saved Search
[**filings_statements_retrieve**](FilingsApi.md#filings_statements_retrieve) | **GET** /filings/{id}/statements/ | Retrieve Filing Statements (As Reported)
[**filings_transcript_retrieve**](FilingsApi.md#filings_transcript_retrieve) | **GET** /filings/{id}/transcript/ | Retrieve a Call&#39;s Structured Transcript


# **filings_document_retrieve**
> bytes filings_document_retrieve(id, format=format)

Retrieve Filing Document

**Cost:** 1 credit per request.

---
Download the filing's main document as one readable file.

If the filing is a ZIP package (`file_extension` is `ZIP`), for example a submission with exhibits and XBRL files or an ESEF report package, this returns the main document from inside it: the HTML or PDF report, or the ESEF XHTML. HTML comes with its images embedded, so the saved file opens complete. `X-Package-Member` names the file it came from.

Any other filing, and a main document over 50 MB (HTML) or 100 MB (other files), redirects to the stored file (`document`), which always holds the full package. A 200 is charged at the price shown; a redirect is free.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.
    format = 'format_example' # str | No effect on a successful response, which is always the filing's own document or a redirect to it. Kept for compatibility. (optional)

    try:
        # Retrieve Filing Document
        api_response = await api_instance.filings_document_retrieve(id, format=format)
        print("The response of FilingsApi->filings_document_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_document_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 
 **format** | **str**| No effect on a successful response, which is always the filing&#39;s own document or a redirect to it. Kept for compatibility. | [optional] 

### Return type

**bytes**

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The main document, with its own Content-Type (e.g. text/html, application/xhtml+xml, application/pdf). |  -  |
**302** | The filing is not a package, or its main document is over the size cap: redirect to the stored file. |  -  |
**404** | Not Found. The filing has no document, or its package is unreadable or empty. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_facts_retrieve**
> FilingsFactsRetrieve200Response filings_facts_retrieve(id, method=method, page=page, page_size=page_size, scope=scope, statement=statement)

List Filing Facts (As Reported)

**Cost:** 40 credits per request, or 0 when the response carries no value. Billed per page.

---
**Experimental:** the response may change without an API version bump.

**As reported.** Labels, lines, order and periods are the company's own; nothing is mapped to a standard taxonomy, converted or restated. For standardised line items across companies, use GET /companies/{id}/financials/.

**Where the values come from.** Each value says how it was read (`method`): `xbrl` and `structured` are the company's own tagged or structured statements; `llm` was read from the report itself, where the company files no machine-readable statements. Filings with neither have no facts.

**Not included:** note numbers per line, text facts, and values still under review.

**Values** are exact decimal strings in the stated unit, unscaled: parse them with a decimal type.

Every numeric value the filing reports, one per fact: XBRL first, then by statement (BS, IS, CI, CF, EQ, NOTE, OTHER) and the filing's own order. At most 100 per page; `count` says how many there are before you page, and `statement` narrows the list.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.filings_facts_retrieve200_response import FilingsFactsRetrieve200Response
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.
    method = 'method_example' # str | Only values read this way. (optional)
    page = 56 # int | Page number, from 1. (optional)
    page_size = 56 # int | Facts per page, at most 100 (the default). (optional)
    scope = 'scope_example' # str | Comma-separated: only facts of these scopes (`consolidated`, `separate`, `segment`, `other`, `unknown`). Default: all. (optional)
    statement = 'statement_example' # str | Comma-separated statements: `BS`, `IS`, `CI`, `CF`, `EQ`, `NOTE`, `OTHER`. Default: all. (optional)

    try:
        # List Filing Facts (As Reported)
        api_response = await api_instance.filings_facts_retrieve(id, method=method, page=page, page_size=page_size, scope=scope, statement=statement)
        print("The response of FilingsApi->filings_facts_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_facts_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 
 **method** | **str**| Only values read this way. | [optional] 
 **page** | **int**| Page number, from 1. | [optional] 
 **page_size** | **int**| Facts per page, at most 100 (the default). | [optional] 
 **scope** | **str**| Comma-separated: only facts of these scopes (&#x60;consolidated&#x60;, &#x60;separate&#x60;, &#x60;segment&#x60;, &#x60;other&#x60;, &#x60;unknown&#x60;). Default: all. | [optional] 
 **statement** | **str**| Comma-separated statements: &#x60;BS&#x60;, &#x60;IS&#x60;, &#x60;CI&#x60;, &#x60;CF&#x60;, &#x60;EQ&#x60;, &#x60;NOTE&#x60;, &#x60;OTHER&#x60;. Default: all. | [optional] 

### Return type

[**FilingsFactsRetrieve200Response**](FilingsFactsRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The filing&#39;s facts, paginated. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Filing not found, or the filing has no facts. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_history_retrieve**
> PaginatedFilingHistoryList filings_history_retrieve(id)

Retrieve Filing History (Audit Trail)

**Cost:** 1 credit per request.

---
Retrieve a point-in-time audit trail of material changes made to this filing (e.g., classification or status updates).

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_filing_history_list import PaginatedFilingHistoryList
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.

    try:
        # Retrieve Filing History (Audit Trail)
        api_response = await api_instance.filings_history_retrieve(id)
        print("The response of FilingsApi->filings_history_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_history_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 

### Return type

[**PaginatedFilingHistoryList**](PaginatedFilingHistoryList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. Returns a paginated list of historical changes, ordered newest first. |  -  |
**404** | Not Found. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_list**
> PaginatedFilingSummaryList filings_list(added_to_platform_from=added_to_platform_from, added_to_platform_to=added_to_platform_to, categories=categories, category=category, company=company, company_isin=company_isin, countries=countries, extensions=extensions, file_size_max=file_size_max, file_size_min=file_size_min, fiscal_period=fiscal_period, fiscal_periods=fiscal_periods, fiscal_year=fiscal_year, going_concern_doubt=going_concern_doubt, going_concern_status=going_concern_status, include_companions=include_companions, include_predecessors=include_predecessors, ingestion_mode=ingestion_mode, language=language, languages=languages, lei=lei, listing_status=listing_status, max_confidence=max_confidence, min_confidence=min_confidence, on_watchlist=on_watchlist, ordering=ordering, page=page, page_size=page_size, period_ending_date=period_ending_date, period_ending_date_from=period_ending_date_from, period_ending_date_to=period_ending_date_to, primary_annual_report=primary_annual_report, processing_status=processing_status, processing_statuses=processing_statuses, reasoning_contains=reasoning_contains, release_datetime_from=release_datetime_from, release_datetime_to=release_datetime_to, search=search, source=source, source_filing_type=source_filing_type, sources=sources, type=type, types=types, updated_date_from=updated_date_from, updated_date_to=updated_date_to, view=view, cursor=cursor)

List Filings

**Cost:** 1 credit per request.

---
List filings. All the filters below can be combined.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_filing_summary_list import PaginatedFilingSummaryList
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    added_to_platform_from = '2013-10-20T19:20:30+01:00' # datetime | Filter by date added to platform (inclusive start date, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    added_to_platform_to = '2013-10-20T19:20:30+01:00' # datetime | Filter by date added to platform (inclusive end date, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    categories = 'categories_example' # str | Filter by multiple Filing Category IDs. Comma-separated (e.g., 1,3). (optional)
    category = 56 # int | Filter by a single Filing Category ID. (optional)
    company = 56 # int | Filter by internal Company ID. (optional)
    company_isin = 'company_isin_example' # str | Filter by Company ISIN. Case-insensitive. (optional)
    countries = 'countries_example' # str | Filter by Company country ISO Alpha-2 code(s). Comma-separated for multiple values (e.g., US,GB,DE). (optional)
    extensions = 'extensions_example' # str | Filter by file extension(s). Single (e.g., PDF) or comma-separated (e.g., PDF,XBRL). Case-insensitive. (optional)
    file_size_max = 56 # int | Filter by maximum file size in bytes. (optional)
    file_size_min = 56 # int | Filter by minimum file size in bytes. (optional)
    fiscal_period = 'fiscal_period_example' # str | Fiscal period of the report (`FY` full year, `H1` first half, `9M` nine months, and so on). Exact match. Sources label the half-year report `H1` or `Q2` and the nine-month report `9M` or `Q3`, so to get either label use `fiscal_periods=H1,Q2` or `fiscal_periods=9M,Q3`. Set only on 10-K, 10-K-ESEF, IR and ER filings. (optional)
    fiscal_periods = 'fiscal_periods_example' # str | Comma-separated fiscal periods (e.g. `H1,Q2` for the half-year report, `9M,Q3` for the nine-month report). Case-insensitive. An unknown value returns `400` naming it. (optional)
    fiscal_year = 56 # int | Fiscal year of the report (e.g. `2024`). Set only on annual reports, interim reports and earnings releases (10-K, 10-K-ESEF, IR, ER). (optional)
    going_concern_doubt = True # bool | Filter evaluated annual and interim reports (10-K, 10-K-ESEF, IR, AR) by going-concern doubt. `true` returns filings with an actual going-concern warning (excluding standard auditor boilerplate); `false` returns evaluated filings with no warning. Unevaluated filings are excluded by both values. (optional)
    going_concern_status = 'going_concern_status_example' # str | Filter evaluated filings by going-concern classification: `none`, `material_uncertainty`, `substantial_doubt`, or `non_going_concern_basis`. Comma-separated values accepted (case-insensitive). An unknown value returns `400`. (optional)
    include_companions = True # bool | Include companion data files in type and category filters. Companions are small machine-readable XBRL/XML/JSON files stored beside a report for financial extraction, typed like that report. Most are not converted to markdown and show processing_status SKIPPED; the report beside them carries the text. Default false: type, types, category and categories return the reports only. (optional)
    include_predecessors = True # bool | With `company`, also return the filings of the company's predecessors: the issuers it succeeded by reorganisation or redomicile (its `predecessors` of kind reorganization or other on GET /companies/{id}/, followed back through the chain; merged-in targets and spin-off parents are not included), each up to and including the link's effective date (UTC). Each filing's `company` is still the issuer that filed it. Default false. Requires `company`; `lei` and `company_isin` do not follow predecessors. (optional)
    ingestion_mode = 'ingestion_mode_example' # str | Filter by ingestion mode. Whether the filing was added to the platform promptly after publication. `REALTIME`: added within the source's normal publication delay (5 to 48 hours after `release_datetime`, depending on the source). `BACKFILLED`: everything else, including historical imports and new filings that reached the platform late, for example after a source outage. Set once when the filing is added and not recalculated afterwards. (optional)
    language = 'language_example' # str | Filter by a single filing language ISO 639-1 code (e.g., en). (optional)
    languages = 'languages_example' # str | Filter by filing language ISO 639-1 code(s). Comma-separated for multiple values (e.g., en,de). (optional)
    lei = 'lei_example' # str | Filter by Company Legal Entity Identifier (LEI). Case-insensitive. (optional)
    listing_status = 'listing_status_example' # str | Filter by the issuing company's listing status, e.g. `LISTED` for listed firms only. This is the company's status **today**, not at the time of the filing. Exact, case-sensitive match; an unknown value returns `400`. (optional)
    max_confidence = 3.4 # float | Maximum classifier confidence for the assigned filing type (0.0-1.0). (optional)
    min_confidence = 3.4 # float | Minimum classifier confidence for the assigned filing type (0.0-1.0). (optional)
    on_watchlist = True # bool | `true`: only companies on your watchlist. `false`: exclude them. Omit for all. (optional)
    ordering = 'ordering_example' # str | Which field to use when ordering the results. Available fields: `id`, `release_datetime`, `added_to_platform`, `filing_type_confidence`. Prefix with '-' for descending order (e.g., `-release_datetime`). Rows that tie on the chosen field are ordered by `id` in the same direction, so paging through results with `next` does not repeat or skip a filing as long as the matching filings do not change while you page. `-filing_type_confidence` lists filings without a score first; add `min_confidence=0` to leave those out. (optional)
    page = 56 # int | A page number within the paginated result set. Page depth is capped: (page - 1) x page_size above 50,000 (500,000 inside an added_to_platform_from/added_to_platform_to window of 7 days or less) returns 400 `offset_too_large`, and a page past the last one returns 404 `page_out_of_range`. To walk further, use `cursor`, which has no offset limit. (optional)
    page_size = 56 # int | Number of results to return per page. (optional)
    period_ending_date = 'period_ending_date_example' # str | Exact period end date (YYYY-MM-DD, e.g. `2024-12-31`). Set only on 10-K, 10-K-ESEF, IR and ER filings. (optional)
    period_ending_date_from = 'period_ending_date_from_example' # str | Period end date on or after (YYYY-MM-DD). (optional)
    period_ending_date_to = 'period_ending_date_to_example' # str | Period end date on or before (YYYY-MM-DD). (optional)
    primary_annual_report = True # bool | With `true`, return only annual reports (10-K, 10-K-ESEF) with a fiscal year, one per company and fiscal year, picked from the filings your other filters match: the group (consolidated) report over the parent's separate accounts, a report over an AGM notice or an amendment, the company's own 10-K, 20-F or 40-F over its annual report to shareholders (ARS) or a 10-KT transition report, English over other languages, PDF over HTML over an ESEF package, then the latest release. Combine with `languages` to pick within a language. Requires at least one of: company, company_isin, lei, countries, source, sources, fiscal_year, or a date or period range; otherwise returns 400. (optional)
    processing_status = 'processing_status_example' # str | Filter by processing status. `COMPLETED` means the document has been processed and is ready to download; the other values are still in, or dropped out of, the processing pipeline. Exact, case-sensitive match; an unknown value returns `400`. (optional)
    processing_statuses = 'processing_statuses_example' # str | Comma-separated processing statuses (e.g. `COMPLETED,FAILED`). Case-insensitive. An unknown value returns `400` naming it. (optional)
    reasoning_contains = 'reasoning_contains_example' # str | Case-insensitive match inside the notes kept on how the filing type was set (3+ characters). The notes themselves are not served: `filing_type_reasoning` is always null. Needs at least one other filter (a date range, company, ISIN, LEI, type, category or source), otherwise 400. That filter is not checked for how much it narrows: a very wide one is accepted, and the request may then hit the statement timeout. The notes show what was looked at; they are not our classification policy and can cite rules that do not exist. (optional)
    release_datetime_from = '2013-10-20T19:20:30+01:00' # datetime | Filter by release datetime (inclusive start, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    release_datetime_to = '2013-10-20T19:20:30+01:00' # datetime | Filter by release datetime (inclusive end, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    search = 'search_example' # str | Search across filing title and associated company name and ticker. Case-insensitive. Multiple whitespace-separated terms are AND-combined (each term must match the title, the company name, or exactly one of the company's tickers); trailing legal forms such as `Corporation`, `AG` or `S.p.A.` are ignored, so `Bloom Energy Corporation` finds `Bloom Energy Corp`. (optional)
    source = 3.4 # float | Filter by a single data source ID. (optional)
    source_filing_type = 'source_filing_type_example' # str | The form name exactly as the source publishes it (e.g. `10-Q`, `8-K`). Case-sensitive exact match on free text that varies by source. (optional)
    sources = 'sources_example' # str | Filter by data source ID(s). Comma-separated for multiple values (e.g., 38,40,51). (optional)
    type = 'type_example' # str | One FinancialFilings filing type code (e.g. `10-K`). Unknown codes return 400. Codes are listed at GET /filing-types/; for the source's own form name, use `source_filing_type`. (optional)
    types = 'types_example' # str | Several filing type codes, comma-separated (e.g. `10-K,IR`). Unknown codes return 400. Codes are listed at GET /filing-types/; for the source's own form names, use `source_filing_type`. (optional)
    updated_date_from = '2013-10-20T19:20:30+01:00' # datetime | Filter by the date a filing was last updated on the platform (inclusive start, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    updated_date_to = '2013-10-20T19:20:30+01:00' # datetime | Filter by the date a filing was last updated on the platform (inclusive end, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    view = 'summary' # str | `summary` (default) or `full`, which returns every field of each filing. (optional) (default to 'summary')
    cursor = 'cursor_example' # str | Cursor pagination for walking large result sets, with no offset limit. Send an empty `cursor=` for the first page, then follow `next` until it is null (`previous` is always null). Works with every filter. `ordering` can be `release_datetime`, `added_to_platform` or `id`, in one direction (default: newest `release_datetime` first); ties are ordered by `id`, so nothing repeats or is skipped while the data holds still. Adding `page`, or changing `ordering` mid-walk, returns 400 `invalid_cursor`. On a long history a narrow filter can time out (503) near the end: bound the walk with `release_datetime_from` or `added_to_platform_from`. (optional)

    try:
        # List Filings
        api_response = await api_instance.filings_list(added_to_platform_from=added_to_platform_from, added_to_platform_to=added_to_platform_to, categories=categories, category=category, company=company, company_isin=company_isin, countries=countries, extensions=extensions, file_size_max=file_size_max, file_size_min=file_size_min, fiscal_period=fiscal_period, fiscal_periods=fiscal_periods, fiscal_year=fiscal_year, going_concern_doubt=going_concern_doubt, going_concern_status=going_concern_status, include_companions=include_companions, include_predecessors=include_predecessors, ingestion_mode=ingestion_mode, language=language, languages=languages, lei=lei, listing_status=listing_status, max_confidence=max_confidence, min_confidence=min_confidence, on_watchlist=on_watchlist, ordering=ordering, page=page, page_size=page_size, period_ending_date=period_ending_date, period_ending_date_from=period_ending_date_from, period_ending_date_to=period_ending_date_to, primary_annual_report=primary_annual_report, processing_status=processing_status, processing_statuses=processing_statuses, reasoning_contains=reasoning_contains, release_datetime_from=release_datetime_from, release_datetime_to=release_datetime_to, search=search, source=source, source_filing_type=source_filing_type, sources=sources, type=type, types=types, updated_date_from=updated_date_from, updated_date_to=updated_date_to, view=view, cursor=cursor)
        print("The response of FilingsApi->filings_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **added_to_platform_from** | **datetime**| Filter by date added to platform (inclusive start date, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **added_to_platform_to** | **datetime**| Filter by date added to platform (inclusive end date, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **categories** | **str**| Filter by multiple Filing Category IDs. Comma-separated (e.g., 1,3). | [optional] 
 **category** | **int**| Filter by a single Filing Category ID. | [optional] 
 **company** | **int**| Filter by internal Company ID. | [optional] 
 **company_isin** | **str**| Filter by Company ISIN. Case-insensitive. | [optional] 
 **countries** | **str**| Filter by Company country ISO Alpha-2 code(s). Comma-separated for multiple values (e.g., US,GB,DE). | [optional] 
 **extensions** | **str**| Filter by file extension(s). Single (e.g., PDF) or comma-separated (e.g., PDF,XBRL). Case-insensitive. | [optional] 
 **file_size_max** | **int**| Filter by maximum file size in bytes. | [optional] 
 **file_size_min** | **int**| Filter by minimum file size in bytes. | [optional] 
 **fiscal_period** | **str**| Fiscal period of the report (&#x60;FY&#x60; full year, &#x60;H1&#x60; first half, &#x60;9M&#x60; nine months, and so on). Exact match. Sources label the half-year report &#x60;H1&#x60; or &#x60;Q2&#x60; and the nine-month report &#x60;9M&#x60; or &#x60;Q3&#x60;, so to get either label use &#x60;fiscal_periods&#x3D;H1,Q2&#x60; or &#x60;fiscal_periods&#x3D;9M,Q3&#x60;. Set only on 10-K, 10-K-ESEF, IR and ER filings. | [optional] 
 **fiscal_periods** | **str**| Comma-separated fiscal periods (e.g. &#x60;H1,Q2&#x60; for the half-year report, &#x60;9M,Q3&#x60; for the nine-month report). Case-insensitive. An unknown value returns &#x60;400&#x60; naming it. | [optional] 
 **fiscal_year** | **int**| Fiscal year of the report (e.g. &#x60;2024&#x60;). Set only on annual reports, interim reports and earnings releases (10-K, 10-K-ESEF, IR, ER). | [optional] 
 **going_concern_doubt** | **bool**| Filter evaluated annual and interim reports (10-K, 10-K-ESEF, IR, AR) by going-concern doubt. &#x60;true&#x60; returns filings with an actual going-concern warning (excluding standard auditor boilerplate); &#x60;false&#x60; returns evaluated filings with no warning. Unevaluated filings are excluded by both values. | [optional] 
 **going_concern_status** | **str**| Filter evaluated filings by going-concern classification: &#x60;none&#x60;, &#x60;material_uncertainty&#x60;, &#x60;substantial_doubt&#x60;, or &#x60;non_going_concern_basis&#x60;. Comma-separated values accepted (case-insensitive). An unknown value returns &#x60;400&#x60;. | [optional] 
 **include_companions** | **bool**| Include companion data files in type and category filters. Companions are small machine-readable XBRL/XML/JSON files stored beside a report for financial extraction, typed like that report. Most are not converted to markdown and show processing_status SKIPPED; the report beside them carries the text. Default false: type, types, category and categories return the reports only. | [optional] 
 **include_predecessors** | **bool**| With &#x60;company&#x60;, also return the filings of the company&#39;s predecessors: the issuers it succeeded by reorganisation or redomicile (its &#x60;predecessors&#x60; of kind reorganization or other on GET /companies/{id}/, followed back through the chain; merged-in targets and spin-off parents are not included), each up to and including the link&#39;s effective date (UTC). Each filing&#39;s &#x60;company&#x60; is still the issuer that filed it. Default false. Requires &#x60;company&#x60;; &#x60;lei&#x60; and &#x60;company_isin&#x60; do not follow predecessors. | [optional] 
 **ingestion_mode** | **str**| Filter by ingestion mode. Whether the filing was added to the platform promptly after publication. &#x60;REALTIME&#x60;: added within the source&#39;s normal publication delay (5 to 48 hours after &#x60;release_datetime&#x60;, depending on the source). &#x60;BACKFILLED&#x60;: everything else, including historical imports and new filings that reached the platform late, for example after a source outage. Set once when the filing is added and not recalculated afterwards. | [optional] 
 **language** | **str**| Filter by a single filing language ISO 639-1 code (e.g., en). | [optional] 
 **languages** | **str**| Filter by filing language ISO 639-1 code(s). Comma-separated for multiple values (e.g., en,de). | [optional] 
 **lei** | **str**| Filter by Company Legal Entity Identifier (LEI). Case-insensitive. | [optional] 
 **listing_status** | **str**| Filter by the issuing company&#39;s listing status, e.g. &#x60;LISTED&#x60; for listed firms only. This is the company&#39;s status **today**, not at the time of the filing. Exact, case-sensitive match; an unknown value returns &#x60;400&#x60;. | [optional] 
 **max_confidence** | **float**| Maximum classifier confidence for the assigned filing type (0.0-1.0). | [optional] 
 **min_confidence** | **float**| Minimum classifier confidence for the assigned filing type (0.0-1.0). | [optional] 
 **on_watchlist** | **bool**| &#x60;true&#x60;: only companies on your watchlist. &#x60;false&#x60;: exclude them. Omit for all. | [optional] 
 **ordering** | **str**| Which field to use when ordering the results. Available fields: &#x60;id&#x60;, &#x60;release_datetime&#x60;, &#x60;added_to_platform&#x60;, &#x60;filing_type_confidence&#x60;. Prefix with &#39;-&#39; for descending order (e.g., &#x60;-release_datetime&#x60;). Rows that tie on the chosen field are ordered by &#x60;id&#x60; in the same direction, so paging through results with &#x60;next&#x60; does not repeat or skip a filing as long as the matching filings do not change while you page. &#x60;-filing_type_confidence&#x60; lists filings without a score first; add &#x60;min_confidence&#x3D;0&#x60; to leave those out. | [optional] 
 **page** | **int**| A page number within the paginated result set. Page depth is capped: (page - 1) x page_size above 50,000 (500,000 inside an added_to_platform_from/added_to_platform_to window of 7 days or less) returns 400 &#x60;offset_too_large&#x60;, and a page past the last one returns 404 &#x60;page_out_of_range&#x60;. To walk further, use &#x60;cursor&#x60;, which has no offset limit. | [optional] 
 **page_size** | **int**| Number of results to return per page. | [optional] 
 **period_ending_date** | **str**| Exact period end date (YYYY-MM-DD, e.g. &#x60;2024-12-31&#x60;). Set only on 10-K, 10-K-ESEF, IR and ER filings. | [optional] 
 **period_ending_date_from** | **str**| Period end date on or after (YYYY-MM-DD). | [optional] 
 **period_ending_date_to** | **str**| Period end date on or before (YYYY-MM-DD). | [optional] 
 **primary_annual_report** | **bool**| With &#x60;true&#x60;, return only annual reports (10-K, 10-K-ESEF) with a fiscal year, one per company and fiscal year, picked from the filings your other filters match: the group (consolidated) report over the parent&#39;s separate accounts, a report over an AGM notice or an amendment, the company&#39;s own 10-K, 20-F or 40-F over its annual report to shareholders (ARS) or a 10-KT transition report, English over other languages, PDF over HTML over an ESEF package, then the latest release. Combine with &#x60;languages&#x60; to pick within a language. Requires at least one of: company, company_isin, lei, countries, source, sources, fiscal_year, or a date or period range; otherwise returns 400. | [optional] 
 **processing_status** | **str**| Filter by processing status. &#x60;COMPLETED&#x60; means the document has been processed and is ready to download; the other values are still in, or dropped out of, the processing pipeline. Exact, case-sensitive match; an unknown value returns &#x60;400&#x60;. | [optional] 
 **processing_statuses** | **str**| Comma-separated processing statuses (e.g. &#x60;COMPLETED,FAILED&#x60;). Case-insensitive. An unknown value returns &#x60;400&#x60; naming it. | [optional] 
 **reasoning_contains** | **str**| Case-insensitive match inside the notes kept on how the filing type was set (3+ characters). The notes themselves are not served: &#x60;filing_type_reasoning&#x60; is always null. Needs at least one other filter (a date range, company, ISIN, LEI, type, category or source), otherwise 400. That filter is not checked for how much it narrows: a very wide one is accepted, and the request may then hit the statement timeout. The notes show what was looked at; they are not our classification policy and can cite rules that do not exist. | [optional] 
 **release_datetime_from** | **datetime**| Filter by release datetime (inclusive start, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **release_datetime_to** | **datetime**| Filter by release datetime (inclusive end, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **search** | **str**| Search across filing title and associated company name and ticker. Case-insensitive. Multiple whitespace-separated terms are AND-combined (each term must match the title, the company name, or exactly one of the company&#39;s tickers); trailing legal forms such as &#x60;Corporation&#x60;, &#x60;AG&#x60; or &#x60;S.p.A.&#x60; are ignored, so &#x60;Bloom Energy Corporation&#x60; finds &#x60;Bloom Energy Corp&#x60;. | [optional] 
 **source** | **float**| Filter by a single data source ID. | [optional] 
 **source_filing_type** | **str**| The form name exactly as the source publishes it (e.g. &#x60;10-Q&#x60;, &#x60;8-K&#x60;). Case-sensitive exact match on free text that varies by source. | [optional] 
 **sources** | **str**| Filter by data source ID(s). Comma-separated for multiple values (e.g., 38,40,51). | [optional] 
 **type** | **str**| One FinancialFilings filing type code (e.g. &#x60;10-K&#x60;). Unknown codes return 400. Codes are listed at GET /filing-types/; for the source&#39;s own form name, use &#x60;source_filing_type&#x60;. | [optional] 
 **types** | **str**| Several filing type codes, comma-separated (e.g. &#x60;10-K,IR&#x60;). Unknown codes return 400. Codes are listed at GET /filing-types/; for the source&#39;s own form names, use &#x60;source_filing_type&#x60;. | [optional] 
 **updated_date_from** | **datetime**| Filter by the date a filing was last updated on the platform (inclusive start, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **updated_date_to** | **datetime**| Filter by the date a filing was last updated on the platform (inclusive end, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **view** | **str**| &#x60;summary&#x60; (default) or &#x60;full&#x60;, which returns every field of each filing. | [optional] [default to &#39;summary&#39;]
 **cursor** | **str**| Cursor pagination for walking large result sets, with no offset limit. Send an empty &#x60;cursor&#x3D;&#x60; for the first page, then follow &#x60;next&#x60; until it is null (&#x60;previous&#x60; is always null). Works with every filter. &#x60;ordering&#x60; can be &#x60;release_datetime&#x60;, &#x60;added_to_platform&#x60; or &#x60;id&#x60;, in one direction (default: newest &#x60;release_datetime&#x60; first); ties are ordered by &#x60;id&#x60;, so nothing repeats or is skipped while the data holds still. Adding &#x60;page&#x60;, or changing &#x60;ordering&#x60; mid-walk, returns 400 &#x60;invalid_cursor&#x60;. On a long history a narrow filter can time out (503) near the end: bound the walk with &#x60;release_datetime_from&#x60; or &#x60;added_to_platform_from&#x60;. | [optional] 

### Return type

[**PaginatedFilingSummaryList**](PaginatedFilingSummaryList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. The response structure will be the full Filing object if &#x60;view&#x3D;full&#x60; is used. |  -  |
**400** | Invalid query parameter, e.g. an unknown &#x60;types&#x60; code or a page beyond the limits. |  -  |
**401** | Unauthorized |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_markdown_outline_retrieve**
> filings_markdown_outline_retrieve(id, limit=limit, max_level=max_level)

Outline of a Filing's Markdown

**Cost:** 6 credits per request (12 for premium filing types).

---
The headings of one filing's processed Markdown, in document order, so you can read the section you need instead of paging the whole filing. Each entry has its heading `level`, cleaned `title`, character `offset` and `length`: pass them as `offset` and `limit` to `GET /filings/{id}/markdown/?offset=&limit=` to read that section (a section longer than 200,000 characters is read in more than one window). `page` is the PDF page of the last `<!-- page N -->` marker before the heading, or null where the conversion has none. Headings are what the conversion marked as headings (`#` lines, whole-line bold where the conversion uses no `#`, and `PART`/`Item`/`Note` lines of periodic reports); repeated page headers, table rows and table-of-contents rows are left out. A short filing or one converted without headings can have few or none: use `GET /filings/{id}/markdown/search/?q=` then. At most `limit` entries come back; past it the deepest levels keep only their longest sections, then the next level up, and `truncated` says so. `scanned_chars` is how much of the document was outlined: all of it, up to 20,000,000 characters or 2,000,000 lines. Billed as one Markdown request, at the price in the Cost line, only when it returns at least one heading; an outline with none bills nothing (on a plan metered in requests it still counts as one request). Through the MCP server it shares the filing's once-a-day Markdown charge with reads and searches of it.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.
    limit = 56 # int | Most entries to return, 1-2,000 (default 500). Past it the deepest level keeps only its longest sections. (optional)
    max_level = 56 # int | Only headings at this level or shallower, 1-6 (default: every level). (optional)

    try:
        # Outline of a Filing's Markdown
        await api_instance.filings_markdown_outline_retrieve(id, limit=limit, max_level=max_level)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_markdown_outline_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 
 **limit** | **int**| Most entries to return, 1-2,000 (default 500). Past it the deepest level keeps only its longest sections. | [optional] 
 **max_level** | **int**| Only headings at this level or shallower, 1-6 (default: every level). | [optional] 

### Return type

void (empty response body)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The headings with their character offsets. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_markdown_retrieve**
> str filings_markdown_retrieve(id, format=format, limit=limit, offset=offset)

Retrieve Filing Markdown

**Cost:** 6 credits per request (12 for premium filing types).

---
Retrieve the raw processed content of a single filing in Markdown format.

**Large filings.** An annual report can run to several hundred thousand tokens. Every response carries `X-Total-Chars`, the full document's length in characters. Pass `offset` and/or `limit` (characters) to read one window instead of the whole document; while characters remain after the window, the response also carries `X-Next-Offset`. To find the part you need first, use `GET /filings/{id}/markdown/search/?q=`. Each call, whole or windowed, is billed as one Markdown request. Through the MCP server, which pages large filings in chunks, a filing's Markdown is billed once per day.

**Call transcripts.** A call transcript we have restructured starts with `# Company: Event title (date)`, then, when the call was released with a known limitation, one line `> Note: ...` saying what it is. The call follows under `## Prepared remarks` and `## Questions and answers` (a call without one of these parts has only the other), and each speaker's turn is headed in bold by the speaker's name, firm and title where known. In the Q&A, questions are tagged `[Q]` and answers `[A]` (`**[Q] Name - Firm - Analyst**`); operator and moderator turns are labelled by speaker. The same call as JSON, with the participants, turn types and the question each answer responds to, is at `GET /filings/{id}/transcript/`.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.
    format = 'format_example' # str | No effect on a successful response, which is always `text/markdown`. Kept for compatibility. (optional)
    limit = 56 # int | Window size in characters, at most 200,000 per request (default 200,000 when only offset is given). Not a cap on the document: omit both offset and limit to get the whole document; `X-Total-Chars` gives its length. (optional)
    offset = 56 # int | Character offset to start reading at (default 0). Passing offset or limit returns a window instead of the whole document. (optional)

    try:
        # Retrieve Filing Markdown
        api_response = await api_instance.filings_markdown_retrieve(id, format=format, limit=limit, offset=offset)
        print("The response of FilingsApi->filings_markdown_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_markdown_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 
 **format** | **str**| No effect on a successful response, which is always &#x60;text/markdown&#x60;. Kept for compatibility. | [optional] 
 **limit** | **int**| Window size in characters, at most 200,000 per request (default 200,000 when only offset is given). Not a cap on the document: omit both offset and limit to get the whole document; &#x60;X-Total-Chars&#x60; gives its length. | [optional] 
 **offset** | **int**| Character offset to start reading at (default 0). Passing offset or limit returns a window instead of the whole document. | [optional] 

### Return type

**str**

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/markdown, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Markdown content of the filing. Filings converted from PDF since 2026-10-22 carry &#x60;&lt;!-- page N --&gt;&#x60; on its own line before each page (N is the PDF page number), and HTML filings that mark their page breaks carry one per marked page, so a quote sits on the page of the last marker above it. Where the page prints a different page number, newer PDF conversions follow the marker on the same line with &#x60;&lt;!-- printed L --&gt;&#x60;, L being that number (&#x60;&lt;!-- page 5 --&gt;&lt;!-- printed 3 --&gt;&#x60;, or &#x60;ii&#x60; on roman front matter), read from the page labels of the PDF or from the numbers in its page margins. Older conversions have none. |  -  |
**403** | Forbidden. Your plan does not include access to this endpoint. |  -  |
**404** | Not Found. The filing has no markdown to serve. &#x60;reason&#x60; says why: &#x60;not_processed&#x60; (no processed record yet), &#x60;no_narrative_content&#x60; (the source genuinely carries no narrative text), or &#x60;content_missing&#x60; (the record exists but its content is unavailable). &#x60;retryable&#x60; is &#x60;true&#x60; only while a conversion is scheduled or running; the response then also carries a &#x60;Retry-After&#x60; header (seconds). When &#x60;retryable&#x60; is &#x60;false&#x60;, do not poll: wait for the filing&#39;s &#x60;markdown_url&#x60; to become non-null. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_markdown_search_create**
> MarkdownBatchSearchResponse filings_markdown_search_create(markdown_batch_search_request)

Search Many Filings at Once

**Cost:** 6 credits per filing with at least one hit (filings with no match are free) (12 for premium filing types); unavailable and skipped filings are free. A filing is billed at most once, however many of your queries it is searched for. `billed_credits` is that credit list price for this request, before the once-per-day MCP markdown dedup; the `X-Credits-Charged` header is the actual charge. On a plan metered in requests, each billed filing counts as one request, and a request that bills nothing still counts as one.

---
Search inside up to 50 filings for up to 3 queries in one call (at most 150 query x filing pairs), with the same case-insensitive matcher and ~440-character snippets as `GET /filings/{id}/markdown/search/`. Queries are trimmed and de-duplicated like `filing_ids` (order kept); results echo the trimmed query.

Every (filing_id, query) pair you send comes back exactly once, with one `status`:
- `hit`: searched, at least one match; snippets returned.
- `no_match`: the full text was searched and the query is not in it. This is the only status that says anything about the document.
- `unavailable` (`reason`: not_found, outside_history_window, not_processed, no_narrative_content, content_missing): we could not search this filing.
- `skipped` (`reason`: deadline, byte_budget, quota): not searched in this request. Retry these.

`unavailable` and `skipped` are NOT evidence that the text is absent: only `no_match` is.

A `no_match` pair also carries `near_matches`, the same approximate passages as the single search returns on a miss (up to 3, holding most of the query's words, each with `match: "approximate"`, `matched_words` and `missing_words`). They do not change the status and are never billed. An empty list means nothing came close; the field is absent when the request ran out of time for them, or they could not be worked out (search that filing on its own to get them).

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.markdown_batch_search_request import MarkdownBatchSearchRequest
from financial_reports_generated_client.models.markdown_batch_search_response import MarkdownBatchSearchResponse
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    markdown_batch_search_request = financial_reports_generated_client.MarkdownBatchSearchRequest() # MarkdownBatchSearchRequest | 

    try:
        # Search Many Filings at Once
        api_response = await api_instance.filings_markdown_search_create(markdown_batch_search_request)
        print("The response of FilingsApi->filings_markdown_search_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_markdown_search_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **markdown_batch_search_request** | [**MarkdownBatchSearchRequest**](MarkdownBatchSearchRequest.md)|  | 

### Return type

[**MarkdownBatchSearchResponse**](MarkdownBatchSearchResponse.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_markdown_search_retrieve**
> filings_markdown_search_retrieve(id, q, max_hits=max_hits)

Search Within a Filing's Markdown

**Cost:** 6 credits per request (12 for premium filing types).

---
Find text inside one filing's processed Markdown without downloading all of it. Case-insensitive substring match. A phrase of two or more words also matches where the conversion split it across lines, table cells or pages, or ran its words together. Exact hits come first in document order, then those split ones, each with ~440 characters of context and its character `offset`. Pass that offset (minus a margin) to `GET /filings/{id}/markdown/?offset=&limit=` to read the surrounding section. `total_hits` counts every match, so you can tell when `max_hits` was spent on the table of contents.

**Near matches.** When nothing matches (`total_hits` 0), the response also carries `near_matches`: up to 3 passages, each at most ~300 characters from first to last matched word, that hold the most of the query's content words (stopwords such as "for" and "the" are ignored; singular and plural, hyphenated and unhyphenated spellings count as the same word). A two-word query needs both words, a longer one at least two thirds of them, and a query with one content word near-matches only another spelling of it ("noncontrolling" finds "non-controlling"), never the word as typed; a query of more than 12 content words gets none. Each is `{offset, snippet, match: "approximate", matched_words, missing_words}`. They are NOT matches: the filing does not contain the query as written, `total_hits` stays 0 and the search is billed as a miss. Read around a near match's `offset` to see whether the filing says the same thing in other words. `near_matches` is an empty list when nothing comes close, and absent when there are hits (or when they could not be worked out within 2 seconds). Billed as one Markdown request, at the price in the Cost line, only when it finds at least one match; a search with no match bills nothing (on a plan metered in requests it still counts as one request).

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.
    q = 'q_example' # str | Text to find (1-200 characters).
    max_hits = 56 # int | Hits to return, 1-50 (default 10). (optional)

    try:
        # Search Within a Filing's Markdown
        await api_instance.filings_markdown_search_retrieve(id, q, max_hits=max_hits)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_markdown_search_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 
 **q** | **str**| Text to find (1-200 characters). | 
 **max_hits** | **int**| Hits to return, 1-50 (default 10). | [optional] 

### Return type

void (empty response body)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Matches with their character offsets; on a miss, approximate &#x60;near_matches&#x60;. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_removed_list**
> PaginatedRemovedFilingList filings_removed_list(since, page_size=page_size, cursor=cursor)

List Removed Filings

**Cost:** 1 credit per request.

---
Filings you could see that are no longer available to you, oldest first.

A filing we withdraw, or move to a company outside your plan, drops out of the filing list and its detail call returns 404, so a copy built by polling would keep it forever. Poll this feed to reconcile: delete every `filing_id` it returns. It is the polling counterpart of the `filing.removed` webhook event, which reaches only filings a webhook was sent.

**How to poll.** Pass `since` (start with the date of your first sync, e.g. `2026-09-01`), follow `next` until it is null, then use the last `removed_at` as `since` next time. A filing can appear more than once; deleting it twice is harmless. Results are in your plan's scope only: countries, sources and watchlist.

**What it covers:** filings withdrawn (`hidden`), byte-identical copies withdrawn in favour of the original (`duplicate_copy`), and filings moved to a company we do not list (`company_hidden`) or outside your plan (`out_of_scope`). Holds (a filing held for review, or a source we have suspended pending a check) and filings that were never public are not listed. A filing that comes back reappears in the filing list with a new `updated_date`.

**Not covered:** a filing deleted outright, a company withdrawn as a whole without its filings changing, and company merges, which `GET /companies/merges/` announces. Moves are covered from 2026-10-01, when they began to be recorded.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_removed_filing_list import PaginatedRemovedFilingList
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    since = '2013-10-20T19:20:30+01:00' # datetime | Only removals at or after this time (ISO 8601; a date means midnight UTC).
    page_size = 56 # int | Results per page (default 100, maximum 1000). (optional)
    cursor = 'cursor_example' # str | Continue a walk: pass the cursor from a `next` link unchanged. (optional)

    try:
        # List Removed Filings
        api_response = await api_instance.filings_removed_list(since, page_size=page_size, cursor=cursor)
        print("The response of FilingsApi->filings_removed_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_removed_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **datetime**| Only removals at or after this time (ISO 8601; a date means midnight UTC). | 
 **page_size** | **int**| Results per page (default 100, maximum 1000). | [optional] 
 **cursor** | **str**| Continue a walk: pass the cursor from a &#x60;next&#x60; link unchanged. | [optional] 

### Return type

[**PaginatedRemovedFilingList**](PaginatedRemovedFilingList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. |  -  |
**400** | Missing or invalid &#x60;since&#x60;, &#x60;cursor&#x60; or &#x60;page_size&#x60;. |  -  |
**401** | Unauthorized |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_retrieve**
> Filing filings_retrieve(id)

Retrieve Filing Details

**Cost:** 1 credit per request.

---
Retrieve detailed information for a single filing by its ID.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.filing import Filing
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.

    try:
        # Retrieve Filing Details
        api_response = await api_instance.filings_retrieve(id)
        print("The response of FilingsApi->filings_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 

### Return type

[**Filing**](Filing.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_list**
> PaginatedFilingSearchResultList filings_search_list(q, added_to_platform_from=added_to_platform_from, added_to_platform_to=added_to_platform_to, companies=companies, company=company, company_isin=company_isin, countries=countries, group_by=group_by, include_companions=include_companions, include_predecessors=include_predecessors, language=language, languages=languages, lei=lei, max_results=max_results, ordering=ordering, page=page, page_size=page_size, release_datetime_from=release_datetime_from, release_datetime_to=release_datetime_to, source=source, sources=sources, type=type, types=types, view=view)

Search Filing Text Across All Filings

**Cost:** 6 credits per request (12 for premium filing types).

---
Find the filings whose text mentions something, across every filing with text. Every returned filing matched the full-text index.

- `q` = full-text content of filings. Filters that can be combined with it: `added_to_platform_from`, `added_to_platform_to`, `companies`, `company`, `company_isin`, `countries`, `include_companions`, `include_predecessors`, `language`, `languages`, `lei`, `release_datetime_from`, `release_datetime_to`, `source`, `sources`, `type`, `types`. Any other filter, and `search` (the company/title name match on `GET /filings/`), returns 400 `filter_not_supported_with_q`.
- `q` is repeatable and its values are alternatives, OR-ed: pass translations and synonyms in the filing languages (`q=buyback&q=share repurchase&q=自社株買い`). At most 5 values, each at most 200 characters.
- `type`/`types` also take regulator form names (`10-Q`, `8-K`, `S-1`, `20-F`): each is searched as the FinancialFilings type(s) its filings are filed under, and `search.types_resolved` says which, with `widens` when those types hold other filings too and `may_miss` when some filings of the form are under a type not included. A code with no mapping returns 400.
- `companies` = up to 50 company ids, comma-separated (with `include_predecessors`, each one's predecessors too, as with `company`).
- `group_by=company` returns one row per company instead of filings: `company_id`, `company_name`, `country_code`, `isin` (primary, or null), `hit_count`, `first_release_datetime`, `last_release_datetime` and `best_filing_id`, best match first, paged like filings. The rows are counted over the first `max_results` matching filings you can see (`search.filings_grouped`), not over every match: with `search.capped` true, counts may be higher and more companies may exist (`search.message`). No `match` snippets; `ordering` is refused. Billed as one page.
- With a `languages` or `countries` filter, a `q` value that is a known finance term ("going concern", "share buyback", "profit warning", "cyberattack"...) is also searched in those filing languages, from a fixed list, weighted below your own terms. `search.expanded_terms` lists what was added. Without either filter, only what you send is searched: send the term in each language yourself.
- Every word of a `q` value must occur (matching folds case and accents and word stems). When a value of 6 or more words matches nothing, the search is retried with 70% of its words, and `search.relaxed_note` says so: prefer short key terms, one per value.
- Results are ordered by relevance (best match first) unless `ordering` is given.
- Only the first `max_results` matches by relevance are paged (default 1000; send `max_results` from 1 to 1000 to change it, up to 10000 on Enterprise and pay-as-you-go plans; a value above your plan's limit is lowered to it, and `search.max_results_note` says so; echoed in `search.max_results`): `count` is the number of those you can see (at most `max_results`); when `search.scan_complete` is false it is a lower bound, not the visible total. `search.capped` true means more matching filings MAY exist beyond what this endpoint pages. `search.scan_complete` false means the scan stopped before checking every candidate (a larger `max_results` gets the same time to scan, so it is more likely to stop early); an EMPTY page with `scan_complete` false is NOT an absence: narrow `q` or the filters and search again. A page past the first `max_results` returns 400 `search_page_past_cap`: narrow `q` or the filters, or raise `max_results`. Each page is billed the same whatever `max_results` is.
- Each result carries `match`, snippets from its text: `{query, hits, total_hits}` with the `q` value that was found literally; `{"query": null, "hits": [], "total_hits": 0}` when the text was read but no value occurs literally (it matched through stemming, accent folding or word segmentation); `null` when snippets were not computed (results after the first 10 of a page, or text that could not be read in time). Neither `null` nor 0 means the filing did not match. `match.truncated` is true when the filing is longer than the 20 MB the index reads, so a match past that point is not found.
- 503 `search_unavailable` when the full-text index cannot be reached; retry later. 503 `search_too_slow` when the search's filters and matches make it too heavy to answer in time: narrow `q` or the filters, or lower `max_results`. Neither is billed.
- At most 5 searches run at a time per account; a search over that usually waits up to 10 seconds for one to finish (at once when too many are already waiting), then is a 429 `search_busy`: retry after `Retry-After` seconds. Not billed.

Billed as one Markdown request per page, at the price in the Cost line, only when the page has at least one result; a page with no results bills nothing (on a plan metered in requests it still counts as one request).

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_filing_search_result_list import PaginatedFilingSearchResultList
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    q = ['q_example'] # List[str] | Text to find in the full text of filings, across all filings. Repeatable: the values are alternatives, OR-ed, so pass translations and synonyms (at most 5, each 1-200 characters). Results are ordered by relevance unless `ordering` is given, and capped at the first `max_results` in that order (default 1000): by relevance, or, when `ordering` leads with `release_datetime` or `added_to_platform`, by that date. Billed as one Markdown request only when the page has at least one result.
    added_to_platform_from = '2013-10-20T19:20:30+01:00' # datetime | Filter by date added to platform (inclusive start date, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    added_to_platform_to = '2013-10-20T19:20:30+01:00' # datetime | Filter by date added to platform (inclusive end date, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    companies = 'companies_example' # str | Up to 50 internal Company IDs, comma-separated (e.g. `12,345`): filings of any of them. With `include_predecessors`, each one's predecessors too, as with `company`. (optional)
    company = 56 # int | Filter by internal Company ID. (optional)
    company_isin = 'company_isin_example' # str | Filter by Company ISIN. Case-insensitive. (optional)
    countries = 'countries_example' # str | Filter by Company country ISO Alpha-2 code(s). Comma-separated for multiple values (e.g., US,GB,DE). (optional)
    group_by = 'group_by_example' # str | `company`: one row per company instead of filings (`company_id`, `company_name`, `country_code`, `isin`, `hit_count`, `first_release_datetime`, `last_release_datetime`, `best_filing_id`), best match first. Counted over the first `max_results` matching filings you can see (without `max_results`, as many as your plan allows), not every match: see `search.filings_grouped`, `search.capped` and `search.message`. Billed as one page. `ordering` is refused with it. (optional)
    include_companions = True # bool | Include companion data files in type and category filters. Companions are small machine-readable XBRL/XML/JSON files stored beside a report for financial extraction, typed like that report. Most are not converted to markdown and show processing_status SKIPPED; the report beside them carries the text. Default false: type, types, category and categories return the reports only. (optional)
    include_predecessors = True # bool | With `company` or `companies`, also return the filings of each company's predecessors (issuers it succeeded by reorganisation or redomicile), each up to the link's effective date. Default false. Requires `company` or `companies`. (optional)
    language = 'language_example' # str | Filter by a single filing language ISO 639-1 code (e.g., en). (optional)
    languages = 'languages_example' # str | Filter by filing language ISO 639-1 code(s). Comma-separated for multiple values (e.g., en,de). (optional)
    lei = 'lei_example' # str | Filter by Company Legal Entity Identifier (LEI). Case-insensitive. (optional)
    max_results = 56 # int | How many matches, best first, this search pages: a whole number from 1 to 1000 (default 1000), up to 10000 on Enterprise and pay-as-you-go plans. `count` and the pages stop there, and `search.max_results` echoes it. A larger value gets the same time to scan, so `search.scan_complete` is more likely to be false. Each page is billed the same whatever this is. A value above your plan's limit is lowered to it (`search.max_results_note` says so); below 1 or not a whole number: 400 `invalid_max_results`. (optional)
    ordering = 'ordering_example' # str | `relevance` (the default: best match first, then newest `release_datetime`, then `id`), or one of `id`, `release_datetime`, `added_to_platform`, `filing_type_confidence`, prefixed with '-' for descending order. Leading with `release_datetime` or `added_to_platform` returns the newest (or oldest) matches of all; any other ordering sorts the first `max_results` matches by relevance. (optional)
    page = 56 # int | A page number within the paginated result set. Page depth is capped: (page - 1) x page_size above 50,000 (500,000 inside an added_to_platform_from/added_to_platform_to window of 7 days or less) returns 400 `offset_too_large`, and a page past the last one returns 404 `page_out_of_range`. To walk further, use `cursor`, which has no offset limit. (optional)
    page_size = 56 # int | Number of results to return per page. (optional)
    release_datetime_from = '2013-10-20T19:20:30+01:00' # datetime | Filter by release datetime (inclusive start, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    release_datetime_to = '2013-10-20T19:20:30+01:00' # datetime | Filter by release datetime (inclusive end, YYYY-MM-DDTHH:MM:SSZ format). (optional)
    source = 3.4 # float | Filter by a single data source ID. (optional)
    sources = 'sources_example' # str | Filter by data source ID(s). Comma-separated for multiple values (e.g., 38,40,51). (optional)
    type = 'type_example' # str | One filing type code (e.g. `10-K`), listed at GET /filing-types/. A regulator form name such as `10-Q` or `8-K` is searched as the type(s) its filings are filed under and reported in `search.types_resolved`; a code with no mapping returns 400. (optional)
    types = 'types_example' # str | Several filing type codes, comma-separated (e.g. `10-K,IR`), listed at GET /filing-types/. Regulator form names such as `10-Q`, `8-K` or `S-1` are searched as the type(s) their filings are filed under and reported in `search.types_resolved`, with `widens` when the types also hold other filings; a code with no mapping returns 400. (optional)
    view = 'summary' # str | `summary` (default) or `full`, which returns every field of each filing. (optional) (default to 'summary')

    try:
        # Search Filing Text Across All Filings
        api_response = await api_instance.filings_search_list(q, added_to_platform_from=added_to_platform_from, added_to_platform_to=added_to_platform_to, companies=companies, company=company, company_isin=company_isin, countries=countries, group_by=group_by, include_companions=include_companions, include_predecessors=include_predecessors, language=language, languages=languages, lei=lei, max_results=max_results, ordering=ordering, page=page, page_size=page_size, release_datetime_from=release_datetime_from, release_datetime_to=release_datetime_to, source=source, sources=sources, type=type, types=types, view=view)
        print("The response of FilingsApi->filings_search_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | [**List[str]**](str.md)| Text to find in the full text of filings, across all filings. Repeatable: the values are alternatives, OR-ed, so pass translations and synonyms (at most 5, each 1-200 characters). Results are ordered by relevance unless &#x60;ordering&#x60; is given, and capped at the first &#x60;max_results&#x60; in that order (default 1000): by relevance, or, when &#x60;ordering&#x60; leads with &#x60;release_datetime&#x60; or &#x60;added_to_platform&#x60;, by that date. Billed as one Markdown request only when the page has at least one result. | 
 **added_to_platform_from** | **datetime**| Filter by date added to platform (inclusive start date, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **added_to_platform_to** | **datetime**| Filter by date added to platform (inclusive end date, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **companies** | **str**| Up to 50 internal Company IDs, comma-separated (e.g. &#x60;12,345&#x60;): filings of any of them. With &#x60;include_predecessors&#x60;, each one&#39;s predecessors too, as with &#x60;company&#x60;. | [optional] 
 **company** | **int**| Filter by internal Company ID. | [optional] 
 **company_isin** | **str**| Filter by Company ISIN. Case-insensitive. | [optional] 
 **countries** | **str**| Filter by Company country ISO Alpha-2 code(s). Comma-separated for multiple values (e.g., US,GB,DE). | [optional] 
 **group_by** | **str**| &#x60;company&#x60;: one row per company instead of filings (&#x60;company_id&#x60;, &#x60;company_name&#x60;, &#x60;country_code&#x60;, &#x60;isin&#x60;, &#x60;hit_count&#x60;, &#x60;first_release_datetime&#x60;, &#x60;last_release_datetime&#x60;, &#x60;best_filing_id&#x60;), best match first. Counted over the first &#x60;max_results&#x60; matching filings you can see (without &#x60;max_results&#x60;, as many as your plan allows), not every match: see &#x60;search.filings_grouped&#x60;, &#x60;search.capped&#x60; and &#x60;search.message&#x60;. Billed as one page. &#x60;ordering&#x60; is refused with it. | [optional] 
 **include_companions** | **bool**| Include companion data files in type and category filters. Companions are small machine-readable XBRL/XML/JSON files stored beside a report for financial extraction, typed like that report. Most are not converted to markdown and show processing_status SKIPPED; the report beside them carries the text. Default false: type, types, category and categories return the reports only. | [optional] 
 **include_predecessors** | **bool**| With &#x60;company&#x60; or &#x60;companies&#x60;, also return the filings of each company&#39;s predecessors (issuers it succeeded by reorganisation or redomicile), each up to the link&#39;s effective date. Default false. Requires &#x60;company&#x60; or &#x60;companies&#x60;. | [optional] 
 **language** | **str**| Filter by a single filing language ISO 639-1 code (e.g., en). | [optional] 
 **languages** | **str**| Filter by filing language ISO 639-1 code(s). Comma-separated for multiple values (e.g., en,de). | [optional] 
 **lei** | **str**| Filter by Company Legal Entity Identifier (LEI). Case-insensitive. | [optional] 
 **max_results** | **int**| How many matches, best first, this search pages: a whole number from 1 to 1000 (default 1000), up to 10000 on Enterprise and pay-as-you-go plans. &#x60;count&#x60; and the pages stop there, and &#x60;search.max_results&#x60; echoes it. A larger value gets the same time to scan, so &#x60;search.scan_complete&#x60; is more likely to be false. Each page is billed the same whatever this is. A value above your plan&#39;s limit is lowered to it (&#x60;search.max_results_note&#x60; says so); below 1 or not a whole number: 400 &#x60;invalid_max_results&#x60;. | [optional] 
 **ordering** | **str**| &#x60;relevance&#x60; (the default: best match first, then newest &#x60;release_datetime&#x60;, then &#x60;id&#x60;), or one of &#x60;id&#x60;, &#x60;release_datetime&#x60;, &#x60;added_to_platform&#x60;, &#x60;filing_type_confidence&#x60;, prefixed with &#39;-&#39; for descending order. Leading with &#x60;release_datetime&#x60; or &#x60;added_to_platform&#x60; returns the newest (or oldest) matches of all; any other ordering sorts the first &#x60;max_results&#x60; matches by relevance. | [optional] 
 **page** | **int**| A page number within the paginated result set. Page depth is capped: (page - 1) x page_size above 50,000 (500,000 inside an added_to_platform_from/added_to_platform_to window of 7 days or less) returns 400 &#x60;offset_too_large&#x60;, and a page past the last one returns 404 &#x60;page_out_of_range&#x60;. To walk further, use &#x60;cursor&#x60;, which has no offset limit. | [optional] 
 **page_size** | **int**| Number of results to return per page. | [optional] 
 **release_datetime_from** | **datetime**| Filter by release datetime (inclusive start, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **release_datetime_to** | **datetime**| Filter by release datetime (inclusive end, YYYY-MM-DDTHH:MM:SSZ format). | [optional] 
 **source** | **float**| Filter by a single data source ID. | [optional] 
 **sources** | **str**| Filter by data source ID(s). Comma-separated for multiple values (e.g., 38,40,51). | [optional] 
 **type** | **str**| One filing type code (e.g. &#x60;10-K&#x60;), listed at GET /filing-types/. A regulator form name such as &#x60;10-Q&#x60; or &#x60;8-K&#x60; is searched as the type(s) its filings are filed under and reported in &#x60;search.types_resolved&#x60;; a code with no mapping returns 400. | [optional] 
 **types** | **str**| Several filing type codes, comma-separated (e.g. &#x60;10-K,IR&#x60;), listed at GET /filing-types/. Regulator form names such as &#x60;10-Q&#x60;, &#x60;8-K&#x60; or &#x60;S-1&#x60; are searched as the type(s) their filings are filed under and reported in &#x60;search.types_resolved&#x60;, with &#x60;widens&#x60; when the types also hold other filings; a code with no mapping returns 400. | [optional] 
 **view** | **str**| &#x60;summary&#x60; (default) or &#x60;full&#x60;, which returns every field of each filing. | [optional] [default to &#39;summary&#39;]

### Return type

[**PaginatedFilingSearchResultList**](PaginatedFilingSearchResultList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**400** | Invalid query parameter: &#x60;q&#x60; missing, too many or too long, a filter value, &#x60;max_results&#x60; out of range (&#x60;invalid_max_results&#x60;), or a page past the full-text cap (&#x60;search_page_past_cap&#x60;). |  -  |
**401** | Unauthorized |  -  |
**429** | Too many searches running (&#x60;search_busy&#x60;), or a plan rate limit. Retry after &#x60;Retry-After&#x60; seconds. Not billed. |  -  |
**503** | The full-text index is unavailable (&#x60;search_unavailable&#x60;: retry later), or this search is too heavy to answer in time (&#x60;search_too_slow&#x60;: narrow q or the filters, or lower max_results). Not billed. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_create**
> SavedSearch filings_search_saved_create(saved_search)

Create Saved Search

Saves a full-text search to watch for new filings. With a `webhook`, FinancialFilings runs it about once an hour, sending the filings added since the last run to your webhook as one `saved_search.hits` event (at most `max_hits_per_run` hits, oldest first; `more` counts the rest, which the next runs send). Without one, pull the new hits yourself with `POST /filings/search/saved/{id}/new/`. Either way the search starts from when it is created: run `GET /filings/search/` for what already matches. Each run or pull that returns hits is billed as one page of `GET /filings/search/`; one with no new hits, or whose delivery fails, is free.

Free: never charged credits.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.saved_search import SavedSearch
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    saved_search = financial_reports_generated_client.SavedSearch() # SavedSearch | 

    try:
        # Create Saved Search
        api_response = await api_instance.filings_search_saved_create(saved_search)
        print("The response of FilingsApi->filings_search_saved_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **saved_search** | [**SavedSearch**](SavedSearch.md)|  | 

### Return type

[**SavedSearch**](SavedSearch.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_destroy**
> filings_search_saved_destroy(id)

Delete Saved Search

Deletes a saved search.

Free: never charged credits.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this saved search.

    try:
        # Delete Saved Search
        await api_instance.filings_search_saved_destroy(id)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this saved search. | 

### Return type

void (empty response body)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_list**
> PaginatedSavedSearchList filings_search_saved_list(page=page, page_size=page_size)

List Saved Searches

Your saved searches.

Free: never charged credits.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_saved_search_list import PaginatedSavedSearchList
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)
    page_size = 56 # int | Number of results to return per page. (optional)

    try:
        # List Saved Searches
        api_response = await api_instance.filings_search_saved_list(page=page, page_size=page_size)
        print("The response of FilingsApi->filings_search_saved_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 
 **page_size** | **int**| Number of results to return per page. | [optional] 

### Return type

[**PaginatedSavedSearchList**](PaginatedSavedSearchList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_new_create**
> SavedSearchPull filings_search_saved_new_create(id, repeat_last_pull=repeat_last_pull)

Pull New Saved Search Hits

Returns the filings added to FinancialFilings that match this saved search and that no earlier pull returned, oldest first, at most `max_hits_per_run`, and records them as returned: each filing is returned once. That includes a filing released long ago that reached FinancialFilings since the last pull, and one whose text arrived late (within 48 hours). Use this instead of re-running `GET /filings/search/` with a moving `release_datetime_from`, which misses both. When `more` is above 0, pull again for the rest. Only for an active saved search with no webhook (409 `delivers_to_webhook` or `saved_search_paused` otherwise). The response is the delivery: hits it returned are not returned again by a later pull, so keep them. If a response was lost, `repeat_last_pull=true` returns the hits of the last pull that returned any, again: no search, no snippets, nothing recorded, free. Billed as one page of `GET /filings/search/` when it returns at least one hit; an empty pull is free.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.saved_search_pull import SavedSearchPull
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this saved search.
    repeat_last_pull = True # bool | true: return the hits of the last pull that returned any, again (with `pulled_at`), instead of pulling. Not billed. (optional)

    try:
        # Pull New Saved Search Hits
        api_response = await api_instance.filings_search_saved_new_create(id, repeat_last_pull=repeat_last_pull)
        print("The response of FilingsApi->filings_search_saved_new_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_new_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this saved search. | 
 **repeat_last_pull** | **bool**| true: return the hits of the last pull that returned any, again (with &#x60;pulled_at&#x60;), instead of pulling. Not billed. | [optional] 

### Return type

[**SavedSearchPull**](SavedSearchPull.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** | The saved search delivers to a webhook (&#x60;delivers_to_webhook&#x60;), or is paused (&#x60;saved_search_paused&#x60;). Not billed. |  -  |
**429** | Too many searches running (&#x60;search_busy&#x60;). Retry after &#x60;Retry-After&#x60; seconds. Not billed. |  -  |
**503** | The full-text index is unavailable (&#x60;search_unavailable&#x60;). Retry later. Not billed. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_partial_update**
> SavedSearch filings_search_saved_partial_update(id, patched_saved_search=patched_saved_search)

Partially Update Saved Search

Changes some fields of a saved search. Its cursor is kept (see Update).

Free: never charged credits.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.patched_saved_search import PatchedSavedSearch
from financial_reports_generated_client.models.saved_search import SavedSearch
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this saved search.
    patched_saved_search = financial_reports_generated_client.PatchedSavedSearch() # PatchedSavedSearch |  (optional)

    try:
        # Partially Update Saved Search
        api_response = await api_instance.filings_search_saved_partial_update(id, patched_saved_search=patched_saved_search)
        print("The response of FilingsApi->filings_search_saved_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this saved search. | 
 **patched_saved_search** | [**PatchedSavedSearch**](PatchedSavedSearch.md)|  | [optional] 

### Return type

[**SavedSearch**](SavedSearch.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_preview_create**
> SavedSearchPreview filings_search_saved_preview_create(id)

Preview Saved Search

Runs the saved search now and returns the hits its next run would deliver, without delivering them or moving its cursor. Billed as one page of `GET /filings/search/`, only when it returns at least one hit.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.saved_search_preview import SavedSearchPreview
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this saved search.

    try:
        # Preview Saved Search
        api_response = await api_instance.filings_search_saved_preview_create(id)
        print("The response of FilingsApi->filings_search_saved_preview_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_preview_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this saved search. | 

### Return type

[**SavedSearchPreview**](SavedSearchPreview.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**429** | Too many searches running (&#x60;search_busy&#x60;). Retry after &#x60;Retry-After&#x60; seconds. Not billed. |  -  |
**503** | The full-text index is unavailable (&#x60;search_unavailable&#x60;). Retry later. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_retrieve**
> SavedSearch filings_search_saved_retrieve(id)

Retrieve Saved Search

One saved search, with how its last run ended.

Free: never charged credits.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.saved_search import SavedSearch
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this saved search.

    try:
        # Retrieve Saved Search
        api_response = await api_instance.filings_search_saved_retrieve(id)
        print("The response of FilingsApi->filings_search_saved_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this saved search. | 

### Return type

[**SavedSearch**](SavedSearch.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_search_saved_update**
> SavedSearch filings_search_saved_update(id, saved_search)

Update Saved Search

Replaces a saved search. Its cursor is kept, so after a change to `params` the next run may also deliver matches of the new search added up to 48 hours before the cursor. Left out, `webhook` is kept; set it to null to pull the search instead, whose first pull then returns what is new since the cursor.

Free: never charged credits.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.saved_search import SavedSearch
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this saved search.
    saved_search = financial_reports_generated_client.SavedSearch() # SavedSearch | 

    try:
        # Update Saved Search
        api_response = await api_instance.filings_search_saved_update(id, saved_search)
        print("The response of FilingsApi->filings_search_saved_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_search_saved_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this saved search. | 
 **saved_search** | [**SavedSearch**](SavedSearch.md)|  | 

### Return type

[**SavedSearch**](SavedSearch.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_statements_retrieve**
> FilingsStatementsRetrieve200Response filings_statements_retrieve(id, method=method, scope=scope, statement=statement)

Retrieve Filing Statements (As Reported)

**Cost:** 40 credits per request, or 0 when the response carries no value.

---
**Experimental:** the response may change without an API version bump.

**As reported.** Labels, lines, order and periods are the company's own; nothing is mapped to a standard taxonomy, converted or restated. For standardised line items across companies, use GET /companies/{id}/financials/.

**Where the values come from.** Each value says how it was read (`method`): `xbrl` and `structured` are the company's own tagged or structured statements; `llm` was read from the report itself, where the company files no machine-readable statements. Filings with neither have no facts.

**Not included:** note numbers per line, text facts, and values still under review.

**Values** are exact decimal strings in the stated unit, unscaled: parse them with a decimal type.

The filing's statements as printed: each statement once, its period columns once, and per line its `values` aligned with `periods`, nested by the company's own presentation (`children`). Values keep the tagged sign; a line the company prints with the opposite sign has `negated: true` and `printed_values`. Statements read from the report are flat. A filing with both returns `xbrl` unless `method` is given.

**One entity.** A filing can print the group's statements and the parent company's own (`separate`) side by side. You get the group's by default, or the company's own where the filing has nothing else; `scope` says which, per statement too, and `scopes_available` lists what else the filing holds. A segment's or another entity's figures are never served as a statement: GET /filings/{id}/facts/ has them, labelled.

**Compared with `include=as_reported` on GET /companies/{id}/financials/:** that breaks down our standardised totals into the company's XBRL lines; this serves the whole statement as printed, including companies without XBRL.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.filings_statements_retrieve200_response import FilingsStatementsRetrieve200Response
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.
    method = 'method_example' # str | Only values read this way. (optional)
    scope = 'scope_example' # str | Whose statements: `separate` for the company's own (parent-only or individual) statements, `all` for both, each table labelled. Default: the group's where the filing has any, else the company's own. (optional)
    statement = 'statement_example' # str | Comma-separated statements: `BS`, `IS`, `CI`, `CF`, `EQ`, `NOTE`, `OTHER`. Default: `BS,IS,CI,CF,EQ`. (optional)

    try:
        # Retrieve Filing Statements (As Reported)
        api_response = await api_instance.filings_statements_retrieve(id, method=method, scope=scope, statement=statement)
        print("The response of FilingsApi->filings_statements_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_statements_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 
 **method** | **str**| Only values read this way. | [optional] 
 **scope** | **str**| Whose statements: &#x60;separate&#x60; for the company&#39;s own (parent-only or individual) statements, &#x60;all&#x60; for both, each table labelled. Default: the group&#39;s where the filing has any, else the company&#39;s own. | [optional] 
 **statement** | **str**| Comma-separated statements: &#x60;BS&#x60;, &#x60;IS&#x60;, &#x60;CI&#x60;, &#x60;CF&#x60;, &#x60;EQ&#x60;, &#x60;NOTE&#x60;, &#x60;OTHER&#x60;. Default: &#x60;BS,IS,CI,CF,EQ&#x60;. | [optional] 

### Return type

[**FilingsStatementsRetrieve200Response**](FilingsStatementsRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The filing&#39;s statements. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Filing not found, or the filing has no statements (when flat numeric facts exist without a presentation structure, the 404 body sets &#x60;code: \&quot;statements_structure_unavailable\&quot;&#x60;, &#x60;facts_available: true&#x60;, &#x60;methods_available&#x60;, and &#x60;reason&#x60; so callers can fall back to GET /filings/{id}/facts/). |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **filings_transcript_retrieve**
> Transcript filings_transcript_retrieve(id)

Retrieve a Call's Structured Transcript

**Cost:** 6 credits per request (12 for premium filing types).

---
The structured version of a call transcript we have restructured, as JSON (`schema_version` `transcript/1`): the company and event, the sections (`prepared_remarks`, `qa`), the participants, and every turn with its speaker, its type (`prepared`, `operator`, `moderator`, `question`, `answer`, `other`) and, for an answer, the question it responds to (`answers_turn`). It carries the same words as the filing's markdown (`GET /filings/{id}/markdown/`), which is rendered from it. A call released with a known limitation also carries `quality`: the limitation's flags and a plain-English note, which the markdown shows under its title. Fields may be added within `transcript/1`, so ignore any field you do not know.

Only call transcripts we have restructured have one; any other filing returns 404 with reason `no_structured_transcript`. When we publish a new version, both this JSON and the markdown change. `X-Transcript-Version` gives the version served. `X-Transcript-Stale: 1` means the underlying recording's transcription has changed since this version was produced; the version is still the one we serve. Each call is billed as one Markdown request.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.transcript import Transcript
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
    api_instance = financial_reports_generated_client.FilingsApi(api_client)
    id = 56 # int | A unique integer value identifying this filing.

    try:
        # Retrieve a Call's Structured Transcript
        api_response = await api_instance.filings_transcript_retrieve(id)
        print("The response of FilingsApi->filings_transcript_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilingsApi->filings_transcript_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this filing. | 

### Return type

[**Transcript**](Transcript.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The structured transcript (&#x60;transcript/1&#x60;). |  -  |
**403** | Forbidden. Your plan does not include access to this endpoint. |  -  |
**404** | Not Found. The filing has no structured transcript to serve. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

