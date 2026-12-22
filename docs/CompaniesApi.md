# financial_reports_generated_client.CompaniesApi

All URIs are relative to *https://api.financialreports.eu*

Method | HTTP request | Description
------------- | ------------- | -------------
[**companies_dividends_retrieve**](CompaniesApi.md#companies_dividends_retrieve) | **GET** /companies/{id}/dividends/ | Retrieve Company Dividends
[**companies_financials_retrieve**](CompaniesApi.md#companies_financials_retrieve) | **GET** /companies/{id}/financials/ | Retrieve Company Financials
[**companies_financials_trust_tiers_retrieve**](CompaniesApi.md#companies_financials_trust_tiers_retrieve) | **GET** /companies/financials/trust-tiers/ | Measured accuracy of each trust tier
[**companies_list**](CompaniesApi.md#companies_list) | **GET** /companies/ | List Companies
[**companies_merges_retrieve**](CompaniesApi.md#companies_merges_retrieve) | **GET** /companies/merges/ | List Company Merges
[**companies_next_annual_report_retrieve**](CompaniesApi.md#companies_next_annual_report_retrieve) | **GET** /companies/{id}/next-annual-report/ | Predict Next Annual Report
[**companies_resolve_create**](CompaniesApi.md#companies_resolve_create) | **POST** /companies/resolve/ | Resolve Companies by Identifier (Batch)
[**companies_retrieve**](CompaniesApi.md#companies_retrieve) | **GET** /companies/{id}/ | Retrieve Company Details
[**companies_sector_kpis_retrieve**](CompaniesApi.md#companies_sector_kpis_retrieve) | **GET** /companies/{id}/sector-kpis/ | Retrieve Company Sector KPIs
[**companies_segments_retrieve**](CompaniesApi.md#companies_segments_retrieve) | **GET** /companies/{id}/segments/ | Retrieve Company Segments
[**companies_series_list**](CompaniesApi.md#companies_series_list) | **GET** /companies/{id}/series/ | List Company Series (As Reported)
[**companies_series_retrieve**](CompaniesApi.md#companies_series_retrieve) | **GET** /companies/{id}/series/{key}/ | Retrieve Company Series (As Reported)
[**companies_splits_retrieve**](CompaniesApi.md#companies_splits_retrieve) | **GET** /companies/{id}/splits/ | Retrieve Company Stock Splits


# **companies_dividends_retrieve**
> CompaniesDividendsRetrieve200Response companies_dividends_retrieve(id, include_predecessors=include_predecessors, status=status)

Retrieve Company Dividends

**Cost:** 40 credits per request.

---
**Experimental:** the response may change without an API version bump.

Returns a company's cash dividends, one per dividend and share class, from the day the company announces them, so an upcoming dividend is listed before its ex-date. Each dividend carries its amount per share as declared, its ex, record and payment dates, and the filing that announced it. A later notice that moves a date updates the dividend and is listed in `date_changes`.

**Stated and derived dates.** Dates are as the company states them. Where a notice leaves the ex-date or record date out, it is computed from the market's settlement rule or from the company's own pattern on its past dividends, and listed with its rule in `derived_dates`; a later notice that states it replaces it.

**Amounts** are exact decimal strings, gross, per share, in the declared currency, as declared. `split_adjusted` carries the amount on today's share basis: divided by every split, reverse split and bonus issue in `/companies/{id}/splits/` that took effect after the notice stating the amount was published.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.companies_dividends_retrieve200_response import CompaniesDividendsRetrieve200Response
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    include_predecessors = True # bool | Also serve the dividends of the company's predecessors: the issuers it succeeded by reorganisation or redomicile (its `predecessors` of kind reorganization or other on GET /companies/{id}/, followed back through the chain), each announced by a notice released up to and including the link's effective date (UTC), as `include_predecessors` does on GET /filings/. A dividend two of them hold (same kind, class, amount, currency and date) is served once, from the nearer company. `split_adjusted` then divides by the predecessors' splits too; a link states no exchange ratio, so each predecessor share counts as one share of its successor. Predecessors your plan cannot see are left out. (optional)
    status = 'status_example' # str | Only dividends in this status. (optional)

    try:
        # Retrieve Company Dividends
        api_response = await api_instance.companies_dividends_retrieve(id, include_predecessors=include_predecessors, status=status)
        print("The response of CompaniesApi->companies_dividends_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_dividends_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **include_predecessors** | **bool**| Also serve the dividends of the company&#39;s predecessors: the issuers it succeeded by reorganisation or redomicile (its &#x60;predecessors&#x60; of kind reorganization or other on GET /companies/{id}/, followed back through the chain), each announced by a notice released up to and including the link&#39;s effective date (UTC), as &#x60;include_predecessors&#x60; does on GET /filings/. A dividend two of them hold (same kind, class, amount, currency and date) is served once, from the nearer company. &#x60;split_adjusted&#x60; then divides by the predecessors&#39; splits too; a link states no exchange ratio, so each predecessor share counts as one share of its successor. Predecessors your plan cannot see are left out. | [optional] 
 **status** | **str**| Only dividends in this status. | [optional] 

### Return type

[**CompaniesDividendsRetrieve200Response**](CompaniesDividendsRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Dividends, latest first. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Company not found. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_financials_retrieve**
> CompaniesFinancialsRetrieve200Response companies_financials_retrieve(id, as_known_at=as_known_at, as_of=as_of, fiscal_period=fiscal_period, fiscal_year=fiscal_year, fiscal_year_from=fiscal_year_from, fiscal_year_to=fiscal_year_to, include=include, include_predecessors=include_predecessors, include_withheld_grades=include_withheld_grades, line_items=line_items, min_trust_grade=min_trust_grade, min_trust_tier=min_trust_tier, statement_type=statement_type, vintage=vintage, currency=currency)

Retrieve Company Financials

**Cost:** 40 credits per request.

---
**Experimental:** the response may change without an API version bump.

**Per-share values are not split-adjusted unless you ask.** EPS, book value per share and share counts, in `periods` and in `standalone_quarters`, are on the share basis of the filing they come from, so a series that spans a stock split is not comparable as served. Pass `include=split_adjusted` for each figure on today's share basis. On `/companies/{id}/dividends/` the `split_adjusted` block is always included, next to the as-declared `amount`; here it is opt-in.

Returns a company's standardized income statement, balance sheet and cash flow statement: `periods`, each holding its `statements`, each holding `line_items`. Use `depth` and `parent_code` on each line item to rebuild the statement hierarchy.

**One statement per period.** When several filings report the same fiscal year, period and statement type, one is selected. A filing with the company's own financials beats one without (such as an employee benefit plan's report), the company's reporting currency beats another currency, and a complete statement beats a fragment. Only then does the latest filing win. A selected statement in a currency other than the company's carries `currency_mismatch: true`.

**Currency.** `currency` is the currency the company presented in, unless you pass `currency=USD` or `currency=EUR`, which translates monetary values at central-bank rates (see the parameter) and keeps the original in `original_value` and `original_currency`. A company that switches currency does not restate earlier years, so without `currency` compare `currency.code` across periods before aggregating. A line item with its own `currency` comes from a dual-currency filing.

**Values.** `value` and `raw_value` are exact decimal strings: parse them with a decimal type. `raw_value` and `scale` are `null` when a figure was computed rather than read off the page. `confidence` is set only where an independent check re-derived the figure and agreed: `null` means unjudged, not low confidence. `source_page` is the page of the filing's PDF a value read from that PDF is printed on, `null` where it is not known.

**Source.** Each statement names its `source_filing`, with `document_url` and `viewer_url` to the document. The full `sources` list, including candidates that were not selected, is only returned to accounts with it enabled; `sources_masked` says which applies.

**Not the bulk dataset.** Comparative statements, restatements, quality flags and stable row ids are only in the S3 `line_items/` delivery. `is_comparative` says whether the selected figures came from a later report's prior-year column.

**Price and history.** One call costs the same however many periods or line items come back. An account limited to a rolling history window gets a `history_window` object; its `max_history_days` is the limit.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.companies_financials_retrieve200_response import CompaniesFinancialsRetrieve200Response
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    as_known_at = 'as_known_at_example' # str | Values as we held them at this time (ISO-8601 datetime, e.g. `2026-10-20T12:00:00Z`; a datetime without an offset is UTC; a bare date `YYYY-MM-DD` means the end of that day in UTC). Each value we corrected or deleted since is served as it was then, a value first written since is left out, and each period's statement is then selected from those values under today's selection rules. Filings not yet released at that time are left out. Combines with `as_of`. History starts at 2026-10-19T17:05:18Z: an earlier time returns `400`; a future time is read as now. Statements are judged and ranked on what we held about them then (company, primary period, currency, filing type, title, release time): a statement moved to another company since is served and flagged `withdrawn_reason`; one moved to this company since is left out. Not reconstructed: period relabels, statements from filings removed since, and the `extraction` block, which is served as it is today. `updated_at` is capped at this time. (optional)
    as_of = 'as_of_example' # str | Filing-date point-in-time cutoff (`YYYY-MM-DD`), for all history: each period is served from the filings we hold that were released on or before `as_of`, so no figure from a later filing is served. Example: with `as_of=2025-03-01`, FY2024 of a company that published its annual report on 2025-03-20 is served from what was out by 2025-03-01 (an earnings release, if we hold one), or not at all. The cutoff is a UTC date on the filing's release time: a regulator that dates filings without a time of day is stored at midnight (UTC, or local midnight in mainland China, so a filing dated D in Beijing counts from D-1 UTC). A filing whose own period had not ended by its release date is left out with all its statements: mostly that date is a placeholder, not when it was published. The filing set is point-in-time; our reading of each filing is current: figures are corrected in place, so each value is today's reading of a filing released by `as_of`. Use `include=first_reported` for each period's figures as the filing that first reported it stated them, each line item's `updated_at` to see when a value last changed, and `as_known_at` for the values as we held them at a past time. That change log starts 2026-10-19: for an earlier `as_of`, values can reflect corrections made later, and `as_known_at` cannot undo them. (optional)
    fiscal_period = 'fiscal_period_example' # str | Filter by fiscal period. (optional)
    fiscal_year = 56 # int | Filter by exact fiscal year (e.g. `2024`). (optional)
    fiscal_year_from = 56 # int | Fiscal year range start (inclusive). (optional)
    fiscal_year_to = 56 # int | Fiscal year range end (inclusive). (optional)
    include = 'include_example' # str | **Per-share figures and share counts are as reported, on each filing's own share basis: pass `split_adjusted` for a series comparable across stock splits.**  Comma-separated. `revisions` adds a `revisions` list to every line item: each recorded change to that value, oldest first, with `old_value` -> `new_value` and a reason category. With `as_known_at`, only the changes up to that time. `preliminary` adds `preliminary_results`: the company's own preliminary figures, published before the report and labelled preliminary, never merged into `periods`. `as_reported` adds `as_reported` to a standardised total read straight from the filer's XBRL whose calculation tree ties: the face lines it is made of, as the filer tagged them. Not served with `as_known_at`. `standalone_quarters` adds `standalone_quarters`: one three-month period per fiscal quarter (H2 for half-year reporters), income statement and cash flow, derived from year-to-date interims where the company reports no three-month figure, each value flagged `reported`, `derived` or `derived_approx`, never merged into `periods`. `split_adjusted` adds `split_adjusted` to every per-share figure (EPS, book value per share) and share count, in `periods` and `standalone_quarters`: the value on today's share basis (or `as_of`'s), next to the unchanged as-reported `value`, with its `adjustment_factor` and the `split_event_ids` from `/companies/{id}/splits/` it applies. Recomputed on every request, so a split re-adjusts history the day it takes effect. Not served with `as_known_at`. `ratios` adds `ratios`: per served fiscal year, fundamental ratios (margins, returns, leverage with and without lease liabilities, liquidity, turnover, growth, cash payout, per share and per employee) computed from the values `periods` serves, each with its `inputs` and `source_filing_ids`, or `null` with a `null_reason`. No ratios on share prices. `first_reported` adds `first_reported` to every statement: the period's figures as the filing that first reported the period as its own stated them, with that filing's id and release time; `null` where no filing did (a period held only as a later report's prior-year column, or a derived one). `vintages` adds `vintages` to every statement: every filing's own figures for the period, oldest first, the original report, later reports of the same period and stored prior-year columns. Available on enterprise plans (even when `sources_masked` is true) and unmasked accounts; omitted on self-serve plans. Both pass the same withholds as `periods`: a value withheld there is `null` here. (optional)
    include_predecessors = True # bool | Also serve the statements of the company's predecessors: the issuers it succeeded by reorganisation or redomicile (its `predecessors` of kind reorganization or other on GET /companies/{id}/, followed back through the chain), each from filings released up to and including the link's effective date (UTC), as `include_predecessors` does on GET /filings/. Each company is selected on its own statements; the requested company's win their periods, and a predecessor fills only periods no nearer company serves. `source_filing` names the filing each statement came from. Predecessors your plan cannot see are left out. With `include=split_adjusted`, values are adjusted by the predecessors' splits too, as GET /companies/{id}/splits/?include_predecessors=true serves them; a link states no exchange ratio, so each predecessor share counts as one share of its successor. Not combined with `as_known_at`, `include=preliminary` or `include=standalone_quarters` (`400`). (optional)
    include_withheld_grades = True # bool | Also serve line items of grade `withheld` (a tier measured below 50% accurate). Without it they are left out, and `trust_grade_withheld` counts them. Cannot be combined with `include=preliminary`, `include=ratios` or `include=standalone_quarters`. (optional)
    line_items = 'line_items_example' # str | Comma-separated KPI codes to include (e.g. `revenue,ebitda,net_income_loss`). Omit to return all extracted line items. Statements with none of the requested codes are dropped. Unknown codes return `400`; see `/line-item-definitions/`. (optional)
    min_trust_grade = 'min_trust_grade_example' # str | Serve only line items of at least this `trust_grade`, best first: `platinum`, `gold`, `silver`, `bronze`. A tier's grade comes from its published accuracy (`/companies/financials/trust-tiers/`); `xbrl` is platinum by definition. A line item with no measured grade (including `derived` and `xbrl-derived`, not measured) is left out whenever this is set, and so is a value served null for another reason (it has no grade either). Cannot be combined with `include=preliminary`, `include=ratios` or `include=standalone_quarters`. (optional)
    min_trust_tier = 'min_trust_tier_example' # str | Select a minimum source-check tier: `xbrl`, `verified`, `accepted` or `review`. These source filters retain their existing membership. Use `min_trust_grade` to select by published accuracy. Cannot be combined with `include=preliminary`, `include=ratios` or `include=standalone_quarters`. (optional)
    statement_type = 'statement_type_example' # str | Filter to a single statement type. (optional)
    vintage = 'vintage_example' # str | Which filing vintage `periods` (and `ratios`, `standalone_quarters`, `split_adjusted`) resolves on (#12035). Default `latest`: latest winning statement per period (as of `as_of` when given). `first_reported`: each period resolves directly on the earliest eligible filing that first reported the period as its own (unfilled, no cross-filing merge, matching `include=first_reported` and bulk `is_first_reported = true`); comparative-only and fill-only periods are omitted. Use `include=vintages` (available on enterprise plans and unmasked accounts) for the full vintage history of every candidate filing. (optional)
    currency = 'currency_example' # str | Optional reporting-currency translation (`USD` or `EUR`, case-insensitive). Omitted returns figures in the issuer's original reporting currency (unchanged). When supplied, Balance Sheet items are translated at closing spot on `period_end_date` and Income Statement / Cash Flow items at the IAS 21 / ASC 830 observed-business-day mean of daily direct quotes over `[period_start_date, period_end_date]` from official central-bank feeds (ECB, Federal Reserve H.10, BIS WS_XRU, statutory pegs). Original values and currencies are preserved as `original_value` and `original_currency`; share counts, ratios, and headcount are never converted; `raw_value`, `scale`, and `source_page` are null on converted items. A value that cannot be translated is null with `fx_null_reason` (on `standalone_quarters.balance_sheet` it keeps its original value and currency). (optional)

    try:
        # Retrieve Company Financials
        api_response = await api_instance.companies_financials_retrieve(id, as_known_at=as_known_at, as_of=as_of, fiscal_period=fiscal_period, fiscal_year=fiscal_year, fiscal_year_from=fiscal_year_from, fiscal_year_to=fiscal_year_to, include=include, include_predecessors=include_predecessors, include_withheld_grades=include_withheld_grades, line_items=line_items, min_trust_grade=min_trust_grade, min_trust_tier=min_trust_tier, statement_type=statement_type, vintage=vintage, currency=currency)
        print("The response of CompaniesApi->companies_financials_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_financials_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **as_known_at** | **str**| Values as we held them at this time (ISO-8601 datetime, e.g. &#x60;2026-10-20T12:00:00Z&#x60;; a datetime without an offset is UTC; a bare date &#x60;YYYY-MM-DD&#x60; means the end of that day in UTC). Each value we corrected or deleted since is served as it was then, a value first written since is left out, and each period&#39;s statement is then selected from those values under today&#39;s selection rules. Filings not yet released at that time are left out. Combines with &#x60;as_of&#x60;. History starts at 2026-10-19T17:05:18Z: an earlier time returns &#x60;400&#x60;; a future time is read as now. Statements are judged and ranked on what we held about them then (company, primary period, currency, filing type, title, release time): a statement moved to another company since is served and flagged &#x60;withdrawn_reason&#x60;; one moved to this company since is left out. Not reconstructed: period relabels, statements from filings removed since, and the &#x60;extraction&#x60; block, which is served as it is today. &#x60;updated_at&#x60; is capped at this time. | [optional] 
 **as_of** | **str**| Filing-date point-in-time cutoff (&#x60;YYYY-MM-DD&#x60;), for all history: each period is served from the filings we hold that were released on or before &#x60;as_of&#x60;, so no figure from a later filing is served. Example: with &#x60;as_of&#x3D;2025-03-01&#x60;, FY2024 of a company that published its annual report on 2025-03-20 is served from what was out by 2025-03-01 (an earnings release, if we hold one), or not at all. The cutoff is a UTC date on the filing&#39;s release time: a regulator that dates filings without a time of day is stored at midnight (UTC, or local midnight in mainland China, so a filing dated D in Beijing counts from D-1 UTC). A filing whose own period had not ended by its release date is left out with all its statements: mostly that date is a placeholder, not when it was published. The filing set is point-in-time; our reading of each filing is current: figures are corrected in place, so each value is today&#39;s reading of a filing released by &#x60;as_of&#x60;. Use &#x60;include&#x3D;first_reported&#x60; for each period&#39;s figures as the filing that first reported it stated them, each line item&#39;s &#x60;updated_at&#x60; to see when a value last changed, and &#x60;as_known_at&#x60; for the values as we held them at a past time. That change log starts 2026-10-19: for an earlier &#x60;as_of&#x60;, values can reflect corrections made later, and &#x60;as_known_at&#x60; cannot undo them. | [optional] 
 **fiscal_period** | **str**| Filter by fiscal period. | [optional] 
 **fiscal_year** | **int**| Filter by exact fiscal year (e.g. &#x60;2024&#x60;). | [optional] 
 **fiscal_year_from** | **int**| Fiscal year range start (inclusive). | [optional] 
 **fiscal_year_to** | **int**| Fiscal year range end (inclusive). | [optional] 
 **include** | **str**| **Per-share figures and share counts are as reported, on each filing&#39;s own share basis: pass &#x60;split_adjusted&#x60; for a series comparable across stock splits.**  Comma-separated. &#x60;revisions&#x60; adds a &#x60;revisions&#x60; list to every line item: each recorded change to that value, oldest first, with &#x60;old_value&#x60; -&gt; &#x60;new_value&#x60; and a reason category. With &#x60;as_known_at&#x60;, only the changes up to that time. &#x60;preliminary&#x60; adds &#x60;preliminary_results&#x60;: the company&#39;s own preliminary figures, published before the report and labelled preliminary, never merged into &#x60;periods&#x60;. &#x60;as_reported&#x60; adds &#x60;as_reported&#x60; to a standardised total read straight from the filer&#39;s XBRL whose calculation tree ties: the face lines it is made of, as the filer tagged them. Not served with &#x60;as_known_at&#x60;. &#x60;standalone_quarters&#x60; adds &#x60;standalone_quarters&#x60;: one three-month period per fiscal quarter (H2 for half-year reporters), income statement and cash flow, derived from year-to-date interims where the company reports no three-month figure, each value flagged &#x60;reported&#x60;, &#x60;derived&#x60; or &#x60;derived_approx&#x60;, never merged into &#x60;periods&#x60;. &#x60;split_adjusted&#x60; adds &#x60;split_adjusted&#x60; to every per-share figure (EPS, book value per share) and share count, in &#x60;periods&#x60; and &#x60;standalone_quarters&#x60;: the value on today&#39;s share basis (or &#x60;as_of&#x60;&#39;s), next to the unchanged as-reported &#x60;value&#x60;, with its &#x60;adjustment_factor&#x60; and the &#x60;split_event_ids&#x60; from &#x60;/companies/{id}/splits/&#x60; it applies. Recomputed on every request, so a split re-adjusts history the day it takes effect. Not served with &#x60;as_known_at&#x60;. &#x60;ratios&#x60; adds &#x60;ratios&#x60;: per served fiscal year, fundamental ratios (margins, returns, leverage with and without lease liabilities, liquidity, turnover, growth, cash payout, per share and per employee) computed from the values &#x60;periods&#x60; serves, each with its &#x60;inputs&#x60; and &#x60;source_filing_ids&#x60;, or &#x60;null&#x60; with a &#x60;null_reason&#x60;. No ratios on share prices. &#x60;first_reported&#x60; adds &#x60;first_reported&#x60; to every statement: the period&#39;s figures as the filing that first reported the period as its own stated them, with that filing&#39;s id and release time; &#x60;null&#x60; where no filing did (a period held only as a later report&#39;s prior-year column, or a derived one). &#x60;vintages&#x60; adds &#x60;vintages&#x60; to every statement: every filing&#39;s own figures for the period, oldest first, the original report, later reports of the same period and stored prior-year columns. Available on enterprise plans (even when &#x60;sources_masked&#x60; is true) and unmasked accounts; omitted on self-serve plans. Both pass the same withholds as &#x60;periods&#x60;: a value withheld there is &#x60;null&#x60; here. | [optional] 
 **include_predecessors** | **bool**| Also serve the statements of the company&#39;s predecessors: the issuers it succeeded by reorganisation or redomicile (its &#x60;predecessors&#x60; of kind reorganization or other on GET /companies/{id}/, followed back through the chain), each from filings released up to and including the link&#39;s effective date (UTC), as &#x60;include_predecessors&#x60; does on GET /filings/. Each company is selected on its own statements; the requested company&#39;s win their periods, and a predecessor fills only periods no nearer company serves. &#x60;source_filing&#x60; names the filing each statement came from. Predecessors your plan cannot see are left out. With &#x60;include&#x3D;split_adjusted&#x60;, values are adjusted by the predecessors&#39; splits too, as GET /companies/{id}/splits/?include_predecessors&#x3D;true serves them; a link states no exchange ratio, so each predecessor share counts as one share of its successor. Not combined with &#x60;as_known_at&#x60;, &#x60;include&#x3D;preliminary&#x60; or &#x60;include&#x3D;standalone_quarters&#x60; (&#x60;400&#x60;). | [optional] 
 **include_withheld_grades** | **bool**| Also serve line items of grade &#x60;withheld&#x60; (a tier measured below 50% accurate). Without it they are left out, and &#x60;trust_grade_withheld&#x60; counts them. Cannot be combined with &#x60;include&#x3D;preliminary&#x60;, &#x60;include&#x3D;ratios&#x60; or &#x60;include&#x3D;standalone_quarters&#x60;. | [optional] 
 **line_items** | **str**| Comma-separated KPI codes to include (e.g. &#x60;revenue,ebitda,net_income_loss&#x60;). Omit to return all extracted line items. Statements with none of the requested codes are dropped. Unknown codes return &#x60;400&#x60;; see &#x60;/line-item-definitions/&#x60;. | [optional] 
 **min_trust_grade** | **str**| Serve only line items of at least this &#x60;trust_grade&#x60;, best first: &#x60;platinum&#x60;, &#x60;gold&#x60;, &#x60;silver&#x60;, &#x60;bronze&#x60;. A tier&#39;s grade comes from its published accuracy (&#x60;/companies/financials/trust-tiers/&#x60;); &#x60;xbrl&#x60; is platinum by definition. A line item with no measured grade (including &#x60;derived&#x60; and &#x60;xbrl-derived&#x60;, not measured) is left out whenever this is set, and so is a value served null for another reason (it has no grade either). Cannot be combined with &#x60;include&#x3D;preliminary&#x60;, &#x60;include&#x3D;ratios&#x60; or &#x60;include&#x3D;standalone_quarters&#x60;. | [optional] 
 **min_trust_tier** | **str**| Select a minimum source-check tier: &#x60;xbrl&#x60;, &#x60;verified&#x60;, &#x60;accepted&#x60; or &#x60;review&#x60;. These source filters retain their existing membership. Use &#x60;min_trust_grade&#x60; to select by published accuracy. Cannot be combined with &#x60;include&#x3D;preliminary&#x60;, &#x60;include&#x3D;ratios&#x60; or &#x60;include&#x3D;standalone_quarters&#x60;. | [optional] 
 **statement_type** | **str**| Filter to a single statement type. | [optional] 
 **vintage** | **str**| Which filing vintage &#x60;periods&#x60; (and &#x60;ratios&#x60;, &#x60;standalone_quarters&#x60;, &#x60;split_adjusted&#x60;) resolves on (#12035). Default &#x60;latest&#x60;: latest winning statement per period (as of &#x60;as_of&#x60; when given). &#x60;first_reported&#x60;: each period resolves directly on the earliest eligible filing that first reported the period as its own (unfilled, no cross-filing merge, matching &#x60;include&#x3D;first_reported&#x60; and bulk &#x60;is_first_reported &#x3D; true&#x60;); comparative-only and fill-only periods are omitted. Use &#x60;include&#x3D;vintages&#x60; (available on enterprise plans and unmasked accounts) for the full vintage history of every candidate filing. | [optional] 
 **currency** | **str**| Optional reporting-currency translation (&#x60;USD&#x60; or &#x60;EUR&#x60;, case-insensitive). Omitted returns figures in the issuer&#39;s original reporting currency (unchanged). When supplied, Balance Sheet items are translated at closing spot on &#x60;period_end_date&#x60; and Income Statement / Cash Flow items at the IAS 21 / ASC 830 observed-business-day mean of daily direct quotes over &#x60;[period_start_date, period_end_date]&#x60; from official central-bank feeds (ECB, Federal Reserve H.10, BIS WS_XRU, statutory pegs). Original values and currencies are preserved as &#x60;original_value&#x60; and &#x60;original_currency&#x60;; share counts, ratios, and headcount are never converted; &#x60;raw_value&#x60;, &#x60;scale&#x60;, and &#x60;source_page&#x60; are null on converted items. A value that cannot be translated is null with &#x60;fx_null_reason&#x60; (on &#x60;standalone_quarters.balance_sheet&#x60; it keeps its original value and currency). | [optional] 

### Return type

[**CompaniesFinancialsRetrieve200Response**](CompaniesFinancialsRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Structured company financials document. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Company not found. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_financials_trust_tiers_retrieve**
> Dict[str, Optional[object]] companies_financials_trust_tiers_retrieve()

Measured accuracy of each trust tier

The grades and accuracy bands of standardised financial values. Direct non-XBRL readings share the pooled page measurement, with its sample size and 95% interval. Includes the reference for issuer-tagged values.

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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)

    try:
        # Measured accuracy of each trust tier
        api_response = await api_instance.companies_financials_trust_tiers_retrieve()
        print("The response of CompaniesApi->companies_financials_trust_tiers_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_financials_trust_tiers_retrieve: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**Dict[str, Optional[object]]**

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_list**
> PaginatedCompanyMinimalList companies_list(cik=cik, countries=countries, date_public_after=date_public_after, date_public_before=date_public_before, date_public_cursor=date_public_cursor, has_going_concern_doubt=has_going_concern_doubt, industry=industry, industry_group=industry_group, isin=isin, lei=lei, listing_status=listing_status, oics_class=oics_class, oics_entity_type=oics_entity_type, oics_group=oics_group, oics_industry=oics_industry, oics_sector=oics_sector, on_watchlist=on_watchlist, ordering=ordering, page=page, page_size=page_size, search=search, sector=sector, sub_industry=sub_industry, ticker=ticker, view=view)

List Companies

**Cost:** 1 credit per request.

---
Retrieve a paginated list of companies.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_company_minimal_list import PaginatedCompanyMinimalList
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    cik = 'cik_example' # str | Filter by SEC Central Index Key (CIK). Accepts padded or bare (`CIK0000320193`, `0000320193` and `320193` are equivalent). The CIK is assigned by the SEC and survives corporate renames, mergers and ticker changes, so it is the stable key for reconciling a securities universe against our coverage. (optional)
    countries = 'countries_example' # str | Filter by Company country ISO Alpha-2 code(s). Comma-separated for multiple values. (optional)
    date_public_after = '2013-10-20' # date | Companies last updated on or after this date (YYYY-MM-DD). Granularity is one day (a Europe/Berlin date). For a full sync, seed the catalogue once first and partition that pass (by `countries=`, say), because offset paging stops at 50,000 rows, well short of the full catalogue. The few companies with no `date_public` yet are never returned by a date filter. A company updated while you page is re-dated, so following `next` can miss it; `date_public_cursor` cannot. De-duplicate by `id` and overlap windows by a day. (optional)
    date_public_before = '2013-10-20' # date | Companies last updated on or before this date (YYYY-MM-DD). Granularity is one day (a Europe/Berlin date). For a full sync, seed the catalogue once first and partition that pass (by `countries=`, say), because offset paging stops at 50,000 rows, well short of the full catalogue. The few companies with no `date_public` yet are never returned by a date filter. A company updated while you page is re-dated, so following `next` can miss it; `date_public_cursor` cannot. De-duplicate by `id` and overlap windows by a day. (optional)
    date_public_cursor = 'date_public_cursor_example' # str | Resume a sync after the last company you received: `YYYY-MM-DD,<id>`, its `date_public` and `id`. Returns the companies after it in (`date_public`, `id`) order, up to and including yesterday, so today's changes arrive tomorrow. Requires `ordering=date_public`. Don't follow `next`: request page 1 again with the cursor set to the last company of each page, until a page comes back empty. Start with `<first date>,0`. A company updated mid-walk is re-dated to today and returned by a later walk, never skipped. Companies with no `date_public` are never returned. (optional)
    has_going_concern_doubt = True # bool | Filter companies by the going-concern status of their most recent evaluated annual or interim report visible to your plan (10-K, 10-K-ESEF, IR, AR). `true` returns companies whose latest evaluated report has an actual going-concern warning; `false` returns companies whose latest evaluated report is clean. Companies with no evaluated report are excluded by both values. (optional)
    industry = 'industry_example' # str | Filter by ISIC Group code. (optional)
    industry_group = 'industry_group_example' # str | Filter by ISIC Division code. (optional)
    isin = 'isin_example' # str | Filter by Company ISIN. Case-insensitive. (optional)
    lei = 'lei_example' # str | Filter by Company Legal Entity Identifier (LEI). Case-insensitive. (optional)
    listing_status = 'listing_status_example' # str | Filter by exchange-listing state (LISTED, DELISTED, SUSPENDED, UNKNOWN, PRE_LISTING).  * `LISTED` - Listed * `DELISTED` - Delisted * `SUSPENDED` - Suspended * `UNKNOWN` - Unknown * `PRE_LISTING` - Pre-listing (optional)
    oics_class = 'oics_class_example' # str | Filter by OICS class code (e.g. `TC.SC.SEM.CHP`). Matches the company's primary class, not its secondaries. OICS v0.4. (optional)
    oics_entity_type = 'oics_entity_type_example' # str | Filter by OICS entity type: OPERATING, HOLDING, FUND, SPAC_SHELL, FINANCING_VEHICLE or PUBLIC_SECTOR. OICS v0.4. (optional)
    oics_group = 'oics_group_example' # str | Filter by OICS industry group code (e.g. `TC.SC`). Matches the company's primary class. OICS v0.4. (optional)
    oics_industry = 'oics_industry_example' # str | Filter by OICS industry code (e.g. `TC.SC.SEM`). Matches the company's primary class. OICS v0.4. (optional)
    oics_sector = 'oics_sector_example' # str | Filter by OICS sector code (e.g. `TC`). Matches the company's primary class. OICS v0.4. (optional)
    on_watchlist = True # bool | Filter by companies on the user's watchlist. Use 'true' to see only watchlist companies, 'false' to exclude them. Omitting the parameter returns all companies. (optional)
    ordering = 'ordering_example' # str | Sort field: `id`, `name`, `date_ipo`, `year_founded`, `country_iso__name`, `date_public` or `relevance`. Prefix with `-` for descending (e.g. `-name`).  `date_public` is the date the record last changed (Europe/Berlin). `-date_public` lists companies without one first; add `date_public_after` to leave those out.  `date_ipo` lists companies without a known IPO date last, `-date_ipo` lists them first.  With `search` or `ticker` and no `ordering`, results are ranked by relevance: exact ticker, exact name, name prefix, then fuzzy match, ties broken by filing volume. `relevance` only works with one of those two. (optional)
    page = 56 # int | A page number within the paginated result set. (optional)
    page_size = 56 # int | Number of results to return per page. (optional)
    search = 'search_example' # str | Search across company name (including former names) and ticker symbol, and by LEI or ISIN from its start (a full code or a leading prefix such as `SE00128`). Case-insensitive, and accent-insensitive on the company name (`Hermes` matches the accented spelling). Multiple whitespace-separated terms are AND-combined (each term must match at least one of the searched fields); trailing legal forms such as `AB`, `AG`, `N.V.` or `plc` are ignored, so `EQT AB` finds `EQT`. Results are relevance-ranked unless an explicit `ordering` is supplied. A search also finds SEC-registered investment managers and funds that file Form 13F or Form N-PX, listed after every other match; their 13F and N-PX filings come from `/filings/?company=<id>` (and all N-PX filings from `/filings/?source_filing_type=N-PX`). (optional)
    sector = 'sector_example' # str | Filter by ISIC Section code. (optional)
    sub_industry = 'sub_industry_example' # str | Filter by ISIC Class code. (optional)
    ticker = 'ticker_example' # str | Filter by stock Ticker symbol. Case-insensitive and separator-insensitive (`BRK.B`, `BRK-B` and `BRK B` are equivalent). Matches the company's primary ticker and its venue listings, so a secondary share class such as `GOOG` resolves to its issuer. A ticker held by several companies on different exchanges returns all of them (`count` above 1). To pin the exchange, append its ISO country code: `WDI.DE`, `1316.HK`. ISO codes, not Yahoo suffixes: `.PA`, `.SG`, `.L` and other Yahoo exchange codes are not read as a market. (optional)
    view = 'summary' # str | Controls the level of detail. Omit for a default 'summary' view, or use 'full' to include all details for each company. (optional) (default to 'summary')

    try:
        # List Companies
        api_response = await api_instance.companies_list(cik=cik, countries=countries, date_public_after=date_public_after, date_public_before=date_public_before, date_public_cursor=date_public_cursor, has_going_concern_doubt=has_going_concern_doubt, industry=industry, industry_group=industry_group, isin=isin, lei=lei, listing_status=listing_status, oics_class=oics_class, oics_entity_type=oics_entity_type, oics_group=oics_group, oics_industry=oics_industry, oics_sector=oics_sector, on_watchlist=on_watchlist, ordering=ordering, page=page, page_size=page_size, search=search, sector=sector, sub_industry=sub_industry, ticker=ticker, view=view)
        print("The response of CompaniesApi->companies_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cik** | **str**| Filter by SEC Central Index Key (CIK). Accepts padded or bare (&#x60;CIK0000320193&#x60;, &#x60;0000320193&#x60; and &#x60;320193&#x60; are equivalent). The CIK is assigned by the SEC and survives corporate renames, mergers and ticker changes, so it is the stable key for reconciling a securities universe against our coverage. | [optional] 
 **countries** | **str**| Filter by Company country ISO Alpha-2 code(s). Comma-separated for multiple values. | [optional] 
 **date_public_after** | **date**| Companies last updated on or after this date (YYYY-MM-DD). Granularity is one day (a Europe/Berlin date). For a full sync, seed the catalogue once first and partition that pass (by &#x60;countries&#x3D;&#x60;, say), because offset paging stops at 50,000 rows, well short of the full catalogue. The few companies with no &#x60;date_public&#x60; yet are never returned by a date filter. A company updated while you page is re-dated, so following &#x60;next&#x60; can miss it; &#x60;date_public_cursor&#x60; cannot. De-duplicate by &#x60;id&#x60; and overlap windows by a day. | [optional] 
 **date_public_before** | **date**| Companies last updated on or before this date (YYYY-MM-DD). Granularity is one day (a Europe/Berlin date). For a full sync, seed the catalogue once first and partition that pass (by &#x60;countries&#x3D;&#x60;, say), because offset paging stops at 50,000 rows, well short of the full catalogue. The few companies with no &#x60;date_public&#x60; yet are never returned by a date filter. A company updated while you page is re-dated, so following &#x60;next&#x60; can miss it; &#x60;date_public_cursor&#x60; cannot. De-duplicate by &#x60;id&#x60; and overlap windows by a day. | [optional] 
 **date_public_cursor** | **str**| Resume a sync after the last company you received: &#x60;YYYY-MM-DD,&lt;id&gt;&#x60;, its &#x60;date_public&#x60; and &#x60;id&#x60;. Returns the companies after it in (&#x60;date_public&#x60;, &#x60;id&#x60;) order, up to and including yesterday, so today&#39;s changes arrive tomorrow. Requires &#x60;ordering&#x3D;date_public&#x60;. Don&#39;t follow &#x60;next&#x60;: request page 1 again with the cursor set to the last company of each page, until a page comes back empty. Start with &#x60;&lt;first date&gt;,0&#x60;. A company updated mid-walk is re-dated to today and returned by a later walk, never skipped. Companies with no &#x60;date_public&#x60; are never returned. | [optional] 
 **has_going_concern_doubt** | **bool**| Filter companies by the going-concern status of their most recent evaluated annual or interim report visible to your plan (10-K, 10-K-ESEF, IR, AR). &#x60;true&#x60; returns companies whose latest evaluated report has an actual going-concern warning; &#x60;false&#x60; returns companies whose latest evaluated report is clean. Companies with no evaluated report are excluded by both values. | [optional] 
 **industry** | **str**| Filter by ISIC Group code. | [optional] 
 **industry_group** | **str**| Filter by ISIC Division code. | [optional] 
 **isin** | **str**| Filter by Company ISIN. Case-insensitive. | [optional] 
 **lei** | **str**| Filter by Company Legal Entity Identifier (LEI). Case-insensitive. | [optional] 
 **listing_status** | **str**| Filter by exchange-listing state (LISTED, DELISTED, SUSPENDED, UNKNOWN, PRE_LISTING).  * &#x60;LISTED&#x60; - Listed * &#x60;DELISTED&#x60; - Delisted * &#x60;SUSPENDED&#x60; - Suspended * &#x60;UNKNOWN&#x60; - Unknown * &#x60;PRE_LISTING&#x60; - Pre-listing | [optional] 
 **oics_class** | **str**| Filter by OICS class code (e.g. &#x60;TC.SC.SEM.CHP&#x60;). Matches the company&#39;s primary class, not its secondaries. OICS v0.4. | [optional] 
 **oics_entity_type** | **str**| Filter by OICS entity type: OPERATING, HOLDING, FUND, SPAC_SHELL, FINANCING_VEHICLE or PUBLIC_SECTOR. OICS v0.4. | [optional] 
 **oics_group** | **str**| Filter by OICS industry group code (e.g. &#x60;TC.SC&#x60;). Matches the company&#39;s primary class. OICS v0.4. | [optional] 
 **oics_industry** | **str**| Filter by OICS industry code (e.g. &#x60;TC.SC.SEM&#x60;). Matches the company&#39;s primary class. OICS v0.4. | [optional] 
 **oics_sector** | **str**| Filter by OICS sector code (e.g. &#x60;TC&#x60;). Matches the company&#39;s primary class. OICS v0.4. | [optional] 
 **on_watchlist** | **bool**| Filter by companies on the user&#39;s watchlist. Use &#39;true&#39; to see only watchlist companies, &#39;false&#39; to exclude them. Omitting the parameter returns all companies. | [optional] 
 **ordering** | **str**| Sort field: &#x60;id&#x60;, &#x60;name&#x60;, &#x60;date_ipo&#x60;, &#x60;year_founded&#x60;, &#x60;country_iso__name&#x60;, &#x60;date_public&#x60; or &#x60;relevance&#x60;. Prefix with &#x60;-&#x60; for descending (e.g. &#x60;-name&#x60;).  &#x60;date_public&#x60; is the date the record last changed (Europe/Berlin). &#x60;-date_public&#x60; lists companies without one first; add &#x60;date_public_after&#x60; to leave those out.  &#x60;date_ipo&#x60; lists companies without a known IPO date last, &#x60;-date_ipo&#x60; lists them first.  With &#x60;search&#x60; or &#x60;ticker&#x60; and no &#x60;ordering&#x60;, results are ranked by relevance: exact ticker, exact name, name prefix, then fuzzy match, ties broken by filing volume. &#x60;relevance&#x60; only works with one of those two. | [optional] 
 **page** | **int**| A page number within the paginated result set. | [optional] 
 **page_size** | **int**| Number of results to return per page. | [optional] 
 **search** | **str**| Search across company name (including former names) and ticker symbol, and by LEI or ISIN from its start (a full code or a leading prefix such as &#x60;SE00128&#x60;). Case-insensitive, and accent-insensitive on the company name (&#x60;Hermes&#x60; matches the accented spelling). Multiple whitespace-separated terms are AND-combined (each term must match at least one of the searched fields); trailing legal forms such as &#x60;AB&#x60;, &#x60;AG&#x60;, &#x60;N.V.&#x60; or &#x60;plc&#x60; are ignored, so &#x60;EQT AB&#x60; finds &#x60;EQT&#x60;. Results are relevance-ranked unless an explicit &#x60;ordering&#x60; is supplied. A search also finds SEC-registered investment managers and funds that file Form 13F or Form N-PX, listed after every other match; their 13F and N-PX filings come from &#x60;/filings/?company&#x3D;&lt;id&gt;&#x60; (and all N-PX filings from &#x60;/filings/?source_filing_type&#x3D;N-PX&#x60;). | [optional] 
 **sector** | **str**| Filter by ISIC Section code. | [optional] 
 **sub_industry** | **str**| Filter by ISIC Class code. | [optional] 
 **ticker** | **str**| Filter by stock Ticker symbol. Case-insensitive and separator-insensitive (&#x60;BRK.B&#x60;, &#x60;BRK-B&#x60; and &#x60;BRK B&#x60; are equivalent). Matches the company&#39;s primary ticker and its venue listings, so a secondary share class such as &#x60;GOOG&#x60; resolves to its issuer. A ticker held by several companies on different exchanges returns all of them (&#x60;count&#x60; above 1). To pin the exchange, append its ISO country code: &#x60;WDI.DE&#x60;, &#x60;1316.HK&#x60;. ISO codes, not Yahoo suffixes: &#x60;.PA&#x60;, &#x60;.SG&#x60;, &#x60;.L&#x60; and other Yahoo exchange codes are not read as a market. | [optional] 
 **view** | **str**| Controls the level of detail. Omit for a default &#39;summary&#39; view, or use &#39;full&#39; to include all details for each company. | [optional] [default to &#39;summary&#39;]

### Return type

[**PaginatedCompanyMinimalList**](PaginatedCompanyMinimalList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. The response structure will be the full Company object if &#x60;view&#x3D;full&#x60; is used. |  -  |
**401** | Unauthorized |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_merges_retrieve**
> PaginatedCompanyMergeList companies_merges_retrieve()

List Company Merges

**Cost:** 1 credit per request.

---
Duplicate-company merges, oldest first.

When two records turn out to describe the same issuer we retire one and keep the other. The retired id disappears from the company list, so a warehouse built by incremental sync would otherwise keep the stale row forever. Poll this feed to reconcile.

**Poll `updated_at_from`, not `merged_at_from`.** Merges can be reversed, and a reversal edits the existing record in place rather than adding a new one: it moves `updated_at` but never `merged_at`. A `reversed_at` on a record you already ingested means the merge no longer holds and `shell_id` is a live company again.

Results are ordered by `merged_at` then `id`, so paging is stable even when a bulk merge writes several records in the same instant. Records are never deleted from this feed.

Covers merges recorded since 2026-06-29. Earlier cleanups predate this log and are not represented; companies removed by hard deletion rather than merge do not appear here either.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.paginated_company_merge_list import PaginatedCompanyMergeList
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)

    try:
        # List Company Merges
        api_response = await api_instance.companies_merges_retrieve()
        print("The response of CompaniesApi->companies_merges_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_merges_retrieve: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**PaginatedCompanyMergeList**](PaginatedCompanyMergeList.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. |  -  |
**401** | Unauthorized |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_next_annual_report_retrieve**
> NextAnnualReport companies_next_annual_report_retrieve(id)

Predict Next Annual Report

Calculates the expected release window for the next annual report from when the company published its last five annual reports. `confidence` is the share of those reports released within the predicted window (0-100), not a probability.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.next_annual_report import NextAnnualReport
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.

    try:
        # Predict Next Annual Report
        api_response = await api_instance.companies_next_annual_report_retrieve(id)
        print("The response of CompaniesApi->companies_next_annual_report_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_next_annual_report_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 

### Return type

[**NextAnnualReport**](NextAnnualReport.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success. Returns the predicted date window and confidence score. |  -  |
**404** | Not Found. Not enough historical data to make a confident prediction. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_resolve_create**
> CompanyResolveResponse companies_resolve_create(company_resolve_request)

Resolve Companies by Identifier (Batch)

**Cost:** 1 credit per request.

---
Match a list of your identifiers to our companies in one request.

Each row can carry any mix of `isin`, `lei`, `cik`, `ticker` and `name`, plus an optional `ref` that is echoed back so you can join results to your rows. Results come back in input order.

**Resolution order:** ISIN, LEI, CIK, ticker, venue ticker, name. The first hit wins, but every identifier you send is checked: if two point to different companies, the row is `ambiguous` with `identifier_conflict` and both in `candidates`.

**A name alone never returns `matched`.** A name-only row is at best `ambiguous`, with candidates to choose from.

**Tickers are checked against your `name`.** Tickers are reused across exchanges, so your name can pick the company that holds the ticker on another venue. A row matched only through a venue ticker is `ambiguous` + `name_disagrees` when the name disagrees, and `matched` + `security_listing_unverified` when you sent no name. If other companies hold the same ticker elsewhere, the row carries `multiple_tickers` and lists them in `candidates`. Add a country code (`WDI.DE`) to pin the exchange.

**Billing:** one request is one call, whatever the row count.

Up to 500 rows per request. Up to 50 rows that need a name lookup get one, within 25 seconds; rows resolved by an identifier don't count. Past either limit, a name-only row returns `not_covered` with `name_tier_skipped`, so split large name-heavy batches.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.company_resolve_request import CompanyResolveRequest
from financial_reports_generated_client.models.company_resolve_response import CompanyResolveResponse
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    company_resolve_request = {"rows":[{"ref":"sheet-row-12","ticker":"GOOG","name":"Alphabet Inc."},{"ref":"sheet-row-13","isin":"US5949181045"},{"ref":"sheet-row-14","cik":"0000320193"},{"ref":"sheet-row-15","name":"A Company We Do Not Cover Ltd"}]} # CompanyResolveRequest | 

    try:
        # Resolve Companies by Identifier (Batch)
        api_response = await api_instance.companies_resolve_create(company_resolve_request)
        print("The response of CompaniesApi->companies_resolve_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_resolve_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **company_resolve_request** | [**CompanyResolveRequest**](CompanyResolveRequest.md)|  | 

### Return type

[**CompanyResolveResponse**](CompanyResolveResponse.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Reconciliation complete. Individual rows may still be unmatched. |  -  |
**400** | Malformed batch: too many rows, no rows, or duplicate &#x60;ref&#x60; values. |  -  |
**401** | Unauthorized |  -  |
**403** | Your API plan does not include access to this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_retrieve**
> Company companies_retrieve(id)

Retrieve Company Details

**Cost:** 1 credit per request.

---
Retrieve detailed information for a single company by its permanent FinancialFilings ID. If a duplicate company record was merged, this endpoint still returns HTTP 200 with `is_merged: true` and `merged_into` pointing to the canonical company (see also `GET /companies/merges/`).

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.company import Company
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.

    try:
        # Retrieve Company Details
        api_response = await api_instance.companies_retrieve(id)
        print("The response of CompaniesApi->companies_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 

### Return type

[**Company**](Company.md)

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

# **companies_sector_kpis_retrieve**
> SectorKpiCompanyResponse companies_sector_kpis_retrieve(id, as_of=as_of, fiscal_period=fiscal_period, fiscal_year=fiscal_year, include_history=include_history, include_predecessors=include_predecessors, metrics=metrics, trust=trust, vertical=vertical)

Retrieve Company Sector KPIs

**Cost:** 40 credits per request.

---
Returns standardized Layer 1 OICS operational KPIs for one company (for example airline capacity and load factor, retail same-store sales and store count, or automaker deliveries and BEV share).

**Point-in-time discipline.** Pass `as_of` (UTC date `YYYY-MM-DD` or ISO-8601 datetime) to restrict results to filings published at or before `as_of` with zero lookahead.

**Multi-document precedence.** By default (`include_history=false`), each `(vertical_id, metric_id, period_end, period_span, qualifiers_hash)` slot resolves to one winning value: for full-year (`FY`) periods, audited annual filings (`10-K`, `10-K-ESEF`, `AR`, `MDA`) take precedence over unaudited earnings releases (`ER`), with higher `trust_tier` (`platinum` over `gold`) and later `release_datetime` breaking ties. Pass `include_history=true` to inspect every historical filing observation.

**Trust tiers and precision.** Only `platinum` and `gold` values are served; `withheld` rows are never returned. Both `canonical_value` and `raw_value` are exact decimal strings.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.sector_kpi_company_response import SectorKpiCompanyResponse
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    as_of = 'as_of_example' # str | Point-in-time cutoff as UTC date (YYYY-MM-DD, end of day UTC) or ISO-8601 datetime (YYYY-MM-DDTHH:MM:SSZ). (optional)
    fiscal_period = 'fiscal_period_example' # str | Filter by fiscal period (FY, Q1, Q2, Q3, Q4, H1, H2, 9M). (optional)
    fiscal_year = 56 # int | Filter by exact fiscal year (e.g. 2025). (optional)
    include_history = True # bool | When true, return all historical filing observations instead of deduplicating each period slot. (optional)
    include_predecessors = True # bool | When true, include filings of visible predecessor companies from reorganization or redomicile chains up to each succession effective date. (optional)
    metrics = 'metrics_example' # str | Comma-separated canonical metric identifiers (e.g. capacity_ask,passenger_load_factor). (optional)
    trust = 'trust_example' # str | Minimum trust tier filter: gold_plus (default, serves platinum and gold) or platinum (platinum only). Withheld rows are never served. (optional)
    vertical = 'vertical_example' # str | Filter by active Layer 1 OICS vertical identifier (e.g. airlines, retail_restaurants, automotive_oem). (optional)

    try:
        # Retrieve Company Sector KPIs
        api_response = await api_instance.companies_sector_kpis_retrieve(id, as_of=as_of, fiscal_period=fiscal_period, fiscal_year=fiscal_year, include_history=include_history, include_predecessors=include_predecessors, metrics=metrics, trust=trust, vertical=vertical)
        print("The response of CompaniesApi->companies_sector_kpis_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_sector_kpis_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **as_of** | **str**| Point-in-time cutoff as UTC date (YYYY-MM-DD, end of day UTC) or ISO-8601 datetime (YYYY-MM-DDTHH:MM:SSZ). | [optional] 
 **fiscal_period** | **str**| Filter by fiscal period (FY, Q1, Q2, Q3, Q4, H1, H2, 9M). | [optional] 
 **fiscal_year** | **int**| Filter by exact fiscal year (e.g. 2025). | [optional] 
 **include_history** | **bool**| When true, return all historical filing observations instead of deduplicating each period slot. | [optional] 
 **include_predecessors** | **bool**| When true, include filings of visible predecessor companies from reorganization or redomicile chains up to each succession effective date. | [optional] 
 **metrics** | **str**| Comma-separated canonical metric identifiers (e.g. capacity_ask,passenger_load_factor). | [optional] 
 **trust** | **str**| Minimum trust tier filter: gold_plus (default, serves platinum and gold) or platinum (platinum only). Withheld rows are never served. | [optional] 
 **vertical** | **str**| Filter by active Layer 1 OICS vertical identifier (e.g. airlines, retail_restaurants, automotive_oem). | [optional] 

### Return type

[**SectorKpiCompanyResponse**](SectorKpiCompanyResponse.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Standardized Layer 1 operational KPIs for the requested company. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Company not found. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_segments_retrieve**
> CompaniesSegmentsRetrieve200Response companies_segments_retrieve(id, axis=axis, include_predecessors=include_predecessors, metric=metric, period=period)

Retrieve Company Segments

**Cost:** 40 credits per request.

---
**Experimental:** the response may change without an API version bump.

Returns a company's business-segment and geographic figures: revenue, operating profit and assets per segment and period, as the company tagged them in its XBRL filings. Available where companies tag their segment note in XBRL: US, Japan, Korea, Chile and India, and the few European companies that tag theirs.

**As reported.** Names, segment definitions and currencies are the company's own; nothing is mapped to a standard taxonomy or converted. `operating_profit` is the company's segment profit measure, which may differ from its consolidated operating income. Revenue is the measure the company tags for most of its segments, external-customer revenue where it tags that, otherwise segment revenue as it totals it. Geographic areas may overlap (a region and a country within it). `concept` and `member` say which tag each figure came from.

**One filing per period and metric.** When several filings report the same metric for the same period, every segment's figure for it comes from the latest of them, so a restated or recast period replaces the original for that metric. Each value names its `source_filing`. Totals, eliminations and reconciling items are left out, and so are figures that also cut a segment by product or another dimension.

**Values** are exact decimal strings: parse them with a decimal type.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.companies_segments_retrieve200_response import CompaniesSegmentsRetrieve200Response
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    axis = 'axis_example' # str | Only business segments or only geographic areas. (optional)
    include_predecessors = True # bool | Also serve the segments of the company's predecessors: the issuers it succeeded by reorganisation or redomicile (its `predecessors` of kind reorganization or other on GET /companies/{id}/, followed back through the chain), from their filings released up to and including the link's effective date (UTC), as `include_predecessors` does on GET /filings/. The latest filing reporting a period and metric wins it, whichever company filed it; `source_filing` names it. Predecessors your plan cannot see are left out. (optional)
    metric = 'metric_example' # str | Only this metric. (optional)
    period = 'period_example' # str | Only periods of this length (`FY`, `9M`, `H`, `Q`). A balance (assets) has no length, so this leaves balances out. (optional)

    try:
        # Retrieve Company Segments
        api_response = await api_instance.companies_segments_retrieve(id, axis=axis, include_predecessors=include_predecessors, metric=metric, period=period)
        print("The response of CompaniesApi->companies_segments_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_segments_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **axis** | **str**| Only business segments or only geographic areas. | [optional] 
 **include_predecessors** | **bool**| Also serve the segments of the company&#39;s predecessors: the issuers it succeeded by reorganisation or redomicile (its &#x60;predecessors&#x60; of kind reorganization or other on GET /companies/{id}/, followed back through the chain), from their filings released up to and including the link&#39;s effective date (UTC), as &#x60;include_predecessors&#x60; does on GET /filings/. The latest filing reporting a period and metric wins it, whichever company filed it; &#x60;source_filing&#x60; names it. Predecessors your plan cannot see are left out. | [optional] 
 **metric** | **str**| Only this metric. | [optional] 
 **period** | **str**| Only periods of this length (&#x60;FY&#x60;, &#x60;9M&#x60;, &#x60;H&#x60;, &#x60;Q&#x60;). A balance (assets) has no length, so this leaves balances out. | [optional] 

### Return type

[**CompaniesSegmentsRetrieve200Response**](CompaniesSegmentsRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Segment figures. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Company not found. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_series_list**
> CompaniesSeriesList200Response companies_series_list(id, as_of=as_of, page=page, page_size=page_size, period=period, search=search)

List Company Series (As Reported)

**Cost:** 40 credits per request, or 0 when the response carries no value. Billed per page.

---
**Experimental:** the response may change without an API version bump.

**As reported, over time.** One series per line the company tags (concept, breakdown, unit, period length), joined across its filings: the newest value for each period, and the version history when a later filing restated one. Nothing is mapped to a standard taxonomy; for standardised line items across companies, use GET /companies/{id}/financials/.

**Where the values come from:** the company's own XBRL or structured statements (`method` `xbrl` or `structured`). Values read from report text are not part of the series.

**Values** are exact decimal strings in the stated unit, unscaled: parse them with a decimal type.

The company's series, the ones with the most periods first, each with its latest value. At most 100 per page; `search` and `period` narrow the list. GET /companies/{id}/series/{key}/ returns one series' full history.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.companies_series_list200_response import CompaniesSeriesList200Response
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    as_of = 'as_of_example' # str | `YYYY-MM-DD`: the values as they were known at the end of that day (UTC), before any later restatement. Not available for the largest companies (422). (optional)
    page = 56 # int | Page number, from 1. (optional)
    page_size = 56 # int | Series per page, at most 100 (the default). (optional)
    period = 'period_example' # str | `annual`: fiscal years and year-end balances; `quarterly`: quarters and all balances. Default: every period length. (optional)
    search = 'search_example' # str | Only series whose label or concept contains this (case-insensitive). (optional)

    try:
        # List Company Series (As Reported)
        api_response = await api_instance.companies_series_list(id, as_of=as_of, page=page, page_size=page_size, period=period, search=search)
        print("The response of CompaniesApi->companies_series_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_series_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **as_of** | **str**| &#x60;YYYY-MM-DD&#x60;: the values as they were known at the end of that day (UTC), before any later restatement. Not available for the largest companies (422). | [optional] 
 **page** | **int**| Page number, from 1. | [optional] 
 **page_size** | **int**| Series per page, at most 100 (the default). | [optional] 
 **period** | **str**| &#x60;annual&#x60;: fiscal years and year-end balances; &#x60;quarterly&#x60;: quarters and all balances. Default: every period length. | [optional] 
 **search** | **str**| Only series whose label or concept contains this (case-insensitive). | [optional] 

### Return type

[**CompaniesSeriesList200Response**](CompaniesSeriesList200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The company&#39;s series, paginated. |  -  |
**400** | Invalid query parameter, e.g. &#x60;period&#x60; or &#x60;as_of&#x60;. |  -  |
**404** | Filing not found, or the company has no series. |  -  |
**422** | &#x60;as_of&#x60; asked for a company whose series are too large to compute on request. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_series_retrieve**
> CompaniesSeriesRetrieve200Response companies_series_retrieve(id, key, as_of=as_of, period=period)

Retrieve Company Series (As Reported)

**Cost:** 40 credits per request, or 0 when the response carries no value.

---
**Experimental:** the response may change without an API version bump.

**As reported, over time.** One series per line the company tags (concept, breakdown, unit, period length), joined across its filings: the newest value for each period, and the version history when a later filing restated one. Nothing is mapped to a standard taxonomy; for standardised line items across companies, use GET /companies/{id}/financials/.

**Where the values come from:** the company's own XBRL or structured statements (`method` `xbrl` or `structured`). Values read from report text are not part of the series.

**Values** are exact decimal strings in the stated unit, unscaled: parse them with a decimal type.

One series' full history: the newest value for each period, its version and, where a later filing restated it, the value it replaced. `members` lists the lines the series joins (a concept the company renamed stays one series), and any member's key finds the series.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.companies_series_retrieve200_response import CompaniesSeriesRetrieve200Response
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    key = 'key_example' # str | A series key from the list, or any of its members' keys.
    as_of = 'as_of_example' # str | `YYYY-MM-DD`: the values as they were known at the end of that day (UTC), before any later restatement. Not available for the largest companies (422). (optional)
    period = 'period_example' # str | `annual`: fiscal years and year-end balances; `quarterly`: quarters and all balances. Default: every period length. (optional)

    try:
        # Retrieve Company Series (As Reported)
        api_response = await api_instance.companies_series_retrieve(id, key, as_of=as_of, period=period)
        print("The response of CompaniesApi->companies_series_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_series_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **key** | **str**| A series key from the list, or any of its members&#39; keys. | 
 **as_of** | **str**| &#x60;YYYY-MM-DD&#x60;: the values as they were known at the end of that day (UTC), before any later restatement. Not available for the largest companies (422). | [optional] 
 **period** | **str**| &#x60;annual&#x60;: fiscal years and year-end balances; &#x60;quarterly&#x60;: quarters and all balances. Default: every period length. | [optional] 

### Return type

[**CompaniesSeriesRetrieve200Response**](CompaniesSeriesRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | One series. |  -  |
**400** | Invalid query parameter, e.g. &#x60;period&#x60; or &#x60;as_of&#x60;. |  -  |
**404** | Filing not found, or no series has this key. |  -  |
**422** | &#x60;as_of&#x60; asked for a company whose series are too large to compute on request. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **companies_splits_retrieve**
> CompaniesSplitsRetrieve200Response companies_splits_retrieve(id, include_predecessors=include_predecessors, status=status)

Retrieve Company Stock Splits

**Cost:** 40 credits per request.

---
**Experimental:** the response may change without an API version bump.

Returns a company's stock splits, reverse splits and bonus issues, newest first, including splits that are announced but not yet effective. Each split is one event, however many notices the company published about it (proposal, approval, record date, completion).

**Ratio.** `ratio_new:ratio_old` is shares after to shares before, in lowest terms: a 4-for-1 split is `4:1`, a 1-for-10 reverse split `1:10`, a bonus issue of one new share for every two held `3:2`. `factor` is the same ratio as one number.

**Dates** are as the company or its exchange stated them; a date that was not stated is `null`, never estimated.

### Example

* Bearer (JWT) Authentication (CognitoJWT):
* Api Key Authentication (ApiKeyAuth):

```python
import financial_reports_generated_client
from financial_reports_generated_client.models.companies_splits_retrieve200_response import CompaniesSplitsRetrieve200Response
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
    api_instance = financial_reports_generated_client.CompaniesApi(api_client)
    id = 56 # int | A unique integer value identifying this company.
    include_predecessors = True # bool | Also serve the splits of the company's predecessors: the issuers it succeeded by reorganisation or redomicile (its `predecessors` of kind reorganization or other on GET /companies/{id}/, followed back through the chain), each dated up to and including the link's effective date. A split two of them hold (same type, ratio and date) is served once, from the nearer company. A link states no exchange ratio, so each predecessor share counts as one share of its successor. Predecessors your plan cannot see are left out. (optional)
    status = 'status_example' # str | Only splits with this status. (optional)

    try:
        # Retrieve Company Stock Splits
        api_response = await api_instance.companies_splits_retrieve(id, include_predecessors=include_predecessors, status=status)
        print("The response of CompaniesApi->companies_splits_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->companies_splits_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this company. | 
 **include_predecessors** | **bool**| Also serve the splits of the company&#39;s predecessors: the issuers it succeeded by reorganisation or redomicile (its &#x60;predecessors&#x60; of kind reorganization or other on GET /companies/{id}/, followed back through the chain), each dated up to and including the link&#39;s effective date. A split two of them hold (same type, ratio and date) is served once, from the nearer company. A link states no exchange ratio, so each predecessor share counts as one share of its successor. Predecessors your plan cannot see are left out. | [optional] 
 **status** | **str**| Only splits with this status. | [optional] 

### Return type

[**CompaniesSplitsRetrieve200Response**](CompaniesSplitsRetrieve200Response.md)

### Authorization

[CognitoJWT](../README.md#CognitoJWT), [ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Split events. |  -  |
**400** | Invalid query parameter. |  -  |
**404** | Company not found. |  -  |
**403** | Missing or invalid API key, or the plan does not include this endpoint. |  -  |
**429** | Rate limit, plan quota or spend cap reached. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

