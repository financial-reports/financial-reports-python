# financial_reports_generated_client.SectorKPIsApi

All URIs are relative to *https://api.financialreports.eu*

Method | HTTP request | Description
------------- | ------------- | -------------
[**sector_kpis_screen_list**](SectorKPIsApi.md#sector_kpis_screen_list) | **GET** /sector-kpis/{vertical_id}/screen/ | Screen Companies by Sector KPIs
[**sector_kpis_verticals_list**](SectorKPIsApi.md#sector_kpis_verticals_list) | **GET** /sector-kpis/verticals/ | List Sector KPI Verticals


# **sector_kpis_screen_list**
> PaginatedSectorKpiScreenRowList sector_kpis_screen_list(vertical_id, as_of=as_of, comparability_tier=comparability_tier, countries=countries, fiscal_period=fiscal_period, fiscal_year=fiscal_year, metrics=metrics, oics=oics, ordering=ordering, page=page, page_size=page_size, qualifier=qualifier, scope=scope, trust=trust)

Screen Companies by Sector KPIs

**Cost:** 40 credits per request.

---
Paginated cross-company peer screener over standardized Layer 1 OICS Sector KPIs for one vertical. Values are normalized into SI-canonical units for direct cross-border comparison and sorting.

By default only whole-company rows appear, excluding issuer-specific as-reported-only values. The four v2 catalogs require a verified primary issuer profile for all scopes. V2 comparisons normally require a standard tier. Use `scope=segment` for slices or `scope=all` for both scopes. Ordinarily, ungraded pre-v2 rows remain eligible and `scope=all` includes all tiers. Insurance `roe_pct` always requires `standard_exact` or `standard_basis_tagged`, even for pre-v2 rows, explicit tiers and `scope=all`. Ungraded values and explicit `comparability_tier=as_reported_only` yield no ROE winners. Use company history for these values. Parent equity ROE is history-only unless ROE peer defaults are published in `default_screen_qualifiers`. When published, each ROE screen selects a single equity, earnings and annualization basis. Override defaults with explicit qualifiers. Filter by a served qualifier such as `qualifier=geo_scope:domestic` or a comparability tier. Filters apply before ranking. Check basis tags even when comparing company totals. For `airlines`, when `SECTOR_KPIS_AIRLINES_ANCILLARY_SCREEN` is enabled (default off), `passenger_unit_revenue_prask` and `passenger_yield` default to the exact two-key pair `revenue_scope=passenger_incl_ancillary` and `ancillary_revenue_basis=included_asc606_ifrs15` on consolidated `/screen/` so missing, unspecified, unknown, combined-reported, total-revenue, and ancillary-exclusive values never rank against each other; pass explicit verified pairs (`qualifier=ancillary_revenue_basis:included_combined_reported`, `qualifier=revenue_scope:passenger_revenue&qualifier=ancillary_revenue_basis:excluded_pure_ticket`, `qualifier=revenue_scope:total_operating_revenue`) or `scope=all` to inspect other bases.

**Deduplication and precedence.** Each `(company, metric_id, period_end, period_span, qualifiers_hash)` slot resolves to one winning filing before pagination: audited annual filings take precedence over unaudited releases for `FY`, followed by `platinum` over `gold` and latest `release_datetime`.

**Visibility and fences.** Only public companies, released non-hidden filings, and rows within the caller plan entitlements (countries, sources, locked watchlist, rolling history window) are served. Withheld values are never returned.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_sector_kpi_screen_row_list import PaginatedSectorKpiScreenRowList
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
    api_instance = financial_reports_generated_client.SectorKPIsApi(api_client)
    vertical_id = 'vertical_id_example' # str | Active Layer 1 OICS vertical identifier (e.g. airlines, retail_restaurants, automotive_oem).
    as_of = 'as_of_example' # str | Point-in-time cutoff as UTC date (YYYY-MM-DD, end of day UTC) or ISO-8601 datetime (YYYY-MM-DDTHH:MM:SSZ). (optional)
    comparability_tier = 'comparability_tier_example' # str | Filter on the reported ADR 0107 comparison basis. Insurance ROE always requires a standard tier. (optional)
    countries = 'countries_example' # str | Comma-separated home listing market ISO 3166-1 alpha-2 country codes (e.g. US,DE,JP). (optional)
    fiscal_period = 'fiscal_period_example' # str | Filter by fiscal period (FY, Q1, Q2, Q3, Q4, H1, H2, 9M). (optional)
    fiscal_year = 56 # int | Filter by exact fiscal year (e.g. 2025). (optional)
    metrics = 'metrics_example' # str | Comma-separated canonical metric identifiers (e.g. capacity_ask,passenger_load_factor). (optional)
    oics = 'oics_example' # str | Comma-separated OICS class or ancestor codes to filter issuers across primary and secondary OICS labels (e.g. CE.EV.EVR.GRO,CL.SV.HSP.RST). (optional)
    ordering = 'ordering_example' # str | Comma-separated sort fields from: canonical_value, release_datetime, period_end, fiscal_year, metric_id, company_name, id. Prefix with - for descending. (optional)
    page = 56 # int | A page number within the paginated result set. (optional)
    page_size = 56 # int | Number of results to return per page. (optional)
    qualifier = 'qualifier_example' # str | Public key:value pair. Repeat distinct keys to require all. Scope labels follow serving case normalization. (optional)
    scope = 'consolidated' # str | Whole-company rows, segment and subset rows, or all scopes. (optional) (default to 'consolidated')
    trust = 'trust_example' # str | Use gold_plus (default) for gold and platinum. On v2, platinum is deprecated because refinery AI imports are capped at gold. The strict filter still returns rows graded platinum by Web invariant checks, if present. Withheld rows are never served. (optional)

    try:
        # Screen Companies by Sector KPIs
        api_response = await api_instance.sector_kpis_screen_list(vertical_id, as_of=as_of, comparability_tier=comparability_tier, countries=countries, fiscal_period=fiscal_period, fiscal_year=fiscal_year, metrics=metrics, oics=oics, ordering=ordering, page=page, page_size=page_size, qualifier=qualifier, scope=scope, trust=trust)
        print("The response of SectorKPIsApi->sector_kpis_screen_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SectorKPIsApi->sector_kpis_screen_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **vertical_id** | **str**| Active Layer 1 OICS vertical identifier (e.g. airlines, retail_restaurants, automotive_oem). | 
 **as_of** | **str**| Point-in-time cutoff as UTC date (YYYY-MM-DD, end of day UTC) or ISO-8601 datetime (YYYY-MM-DDTHH:MM:SSZ). | [optional] 
 **comparability_tier** | **str**| Filter on the reported ADR 0107 comparison basis. Insurance ROE always requires a standard tier. | [optional] 
 **countries** | **str**| Comma-separated home listing market ISO 3166-1 alpha-2 country codes (e.g. US,DE,JP). | [optional] 
 **fiscal_period** | **str**| Filter by fiscal period (FY, Q1, Q2, Q3, Q4, H1, H2, 9M). | [optional] 
 **fiscal_year** | **int**| Filter by exact fiscal year (e.g. 2025). | [optional] 
 **metrics** | **str**| Comma-separated canonical metric identifiers (e.g. capacity_ask,passenger_load_factor). | [optional] 
 **oics** | **str**| Comma-separated OICS class or ancestor codes to filter issuers across primary and secondary OICS labels (e.g. CE.EV.EVR.GRO,CL.SV.HSP.RST). | [optional] 
 **ordering** | **str**| Comma-separated sort fields from: canonical_value, release_datetime, period_end, fiscal_year, metric_id, company_name, id. Prefix with - for descending. | [optional] 
 **page** | **int**| A page number within the paginated result set. | [optional] 
 **page_size** | **int**| Number of results to return per page. | [optional] 
 **qualifier** | **str**| Public key:value pair. Repeat distinct keys to require all. Scope labels follow serving case normalization. | [optional] 
 **scope** | **str**| Whole-company rows, segment and subset rows, or all scopes. | [optional] [default to &#39;consolidated&#39;]
 **trust** | **str**| Use gold_plus (default) for gold and platinum. On v2, platinum is deprecated because refinery AI imports are capped at gold. The strict filter still returns rows graded platinum by Web invariant checks, if present. Withheld rows are never served. | [optional] 

### Return type

[**PaginatedSectorKpiScreenRowList**](PaginatedSectorKpiScreenRowList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Unknown vertical identifier. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sector_kpis_verticals_list**
> SectorKpiVerticalListResponse sector_kpis_verticals_list()

List Sector KPI Verticals

**Cost:** 1 credit per request.

---
Lists every active Layer 1 OICS Sector KPI vertical catalog, including its version, coverage tier, bound OICS v0.4.1 class codes, intra-class sub-profiles, standardized KPI definitions, canonical SI units, qualifiers, and cross-metric invariants. Empty qualifier arrays allow free text. Invariants are definitions, not proof of execution. See trust_filters and deprecated_trust_filters for each catalog. Use gold_plus (default) for gold and platinum. On v2, platinum is deprecated because refinery AI imports are capped at gold. The strict filter still returns rows graded platinum by Web invariant checks, if present. Withheld rows are never served.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.sector_kpi_vertical_list_response import SectorKpiVerticalListResponse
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
    api_instance = financial_reports_generated_client.SectorKPIsApi(api_client)

    try:
        # List Sector KPI Verticals
        api_response = await api_instance.sector_kpis_verticals_list()
        print("The response of SectorKPIsApi->sector_kpis_verticals_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SectorKPIsApi->sector_kpis_verticals_list: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**SectorKpiVerticalListResponse**](SectorKpiVerticalListResponse.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Active Layer 1 OICS Sector KPI vertical catalogs. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

