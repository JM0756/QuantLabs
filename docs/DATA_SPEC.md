# QuantLabs | Data specification

**Contract version 1.0 · Proposed first release · Owners: Finance and Development**

This contract defines the information QuantLabs uses to score companies, run accounting scenarios and replay historical decisions. It supports the requirements in [product_spec.md](product_spec.md) and the implementation gates in [roadmap.md](roadmap.md). Storage and service boundaries follow `ARCHITECTURE.md`. Approved formulas and modeling assumptions belong in `FINANCIAL_METHODOLOGY.md`.

## 1. Data sources and coverage

| Input | Source plan | Refresh and validation |
| --- | --- | --- |
| Financial statements | SEC EDGAR Company Facts for candidate facts, submissions history for filing metadata, original filings for reconciliation | Refresh on new filings or amendments. Match by accession and issuer. |
| Security master | Effective-dated issuer and security mappings from an approved provider or a reviewed pilot file | Update at listings, ticker changes, mergers and delistings. Verify share classes. |
| Daily market data | End-of-day vendor selected after a coverage trial | Refresh after each completed exchange session and check session gaps. |
| Corporate actions | Provider events for splits, distributions, mergers and delistings | Reconcile event dates, prices and amounts against the price series. |
| Historical peers and benchmark | Dated membership records and a documented reference return series | Check coverage on every rebalance date and use matching session and return conventions. |
| Synthetic fixtures | Deterministic, version-controlled local files | Run offline in development and CI. Keep separate from external data. |

**Provider decision.** SEC EDGAR is the proposed source for US filings. Alpha Vantage is a market-data candidate. No commercial feed, plan, coverage guarantee or redistribution permission is assumed. Before selection, record provider, endpoints, historical depth, delisting support, adjustment methodology, request limits, caching and display rights, cost and fallback behavior. Verify coverage with sample issuers and known corporate events.

Use [SEC API documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [SEC developer resources](https://www.sec.gov/about/developer-resources) and [Alpha Vantage endpoint documentation](https://www.alphavantage.co/documentation/) when implementing adapters. Use an identifying client header, provider-specific throttling, caching and bounded retries. Keep provider credentials in ingestion only.

### SEC extraction

For a 10-digit, zero-padded CIK, retrieve `https://data.sec.gov/submissions/CIK{cik}.json` and `https://data.sec.gov/api/xbrl/companyfacts/CIK{cik}.json`. Index filings by accession number. Follow older submission files when the requested history extends beyond the recent records. Preserve the form, accession, filing context, source concept, period and unit for each candidate fact.

A missing standard tag can reflect issuer-specific reporting. Flag ambiguous mappings for review. Use the original filing to resolve them before enabling the metric. A missing tag must never become a reported zero.

## 2. Canonical types and identity

Use typed Parquet files for historical datasets, DuckDB for queries, Polars for table preparation and NumPy for numerical batches. In-memory readers expose the same columns and rules. IDs are strings. Times are UTC timestamps, dates are ISO calendar dates, and exchange sessions are local trading dates. A field is required unless marked optional or conditional.

- **Issuer and security.** An issuer publishes financial statements. A security has a trading history. One issuer can have several securities. Keep stable internal IDs and effective-dated vendor mappings. Tickers are display labels. Use one designated security per issuer for the initial ranking universe.
- **Units.** Preserve original decimals and scale. Store canonical money in base currency units, shares in individual shares, prices in currency per share and ratios as fractions. A 5% relative change is `0.05`. A five-percentage-point margin change is an absolute fraction change of `0.05`. Require the scenario change type explicitly.
- **Precision.** Use decimal values for stored financial amounts and ledger entries with documented column scales. Preserve raw text for audit where permitted. Use finite Float64 arrays during scoring. Serialize missing values as JSON null with a reason. Round for display only.
- **Currency.** Start with USD comparables. Exclude incompatible currencies with `unsupported_currency` until an explicit dated FX policy exists.
- **Versioning.** An observation records the period it describes, when it became knowable and when QuantLabs retrieved it. Corrected records are new versions. Keep all versions required to replay retained snapshots.

## 3. Dataset contracts

All provider rows carry `source_id`, `source_record_id`, `retrieved_at` and a stable `record_id`. Where a provider lacks a reliable record key, derive it from the source document and observation context. Keep exact duplicate ingestion idempotent. Quarantine conflicting values for the same version.

| Dataset | Row identity | Required payload |
| --- | --- | --- |
| `securities` | security_id, valid_from, available_at | issuer_id, ticker, exchange, currency, sector, ranking_security flag, optional valid_to and CIK |
| `filings` | issuer_id, filing_id | form, filed_date, period_end, available_at, availability_basis, source_url, optional accepted_at and superseded_filing_id |
| `facts` | issuer_id, metric_id, period, filing_id, context_id, unit | period_kind, period_end, conditional period_start, value, unit, conditional currency, concept, available_at, quality_flag |
| `prices` | security_id, session, available_at, source_id | close, currency, adjustment_basis, optional volume and open, quality_flag |
| `actions` | security_id, event_id, available_at | event_type, effective_at, conditional amount, currency, split ratio, ex_date, pay_date, successor ID or settlement value |
| `membership` | universe_id, security_id, valid_from, available_at | optional valid_to, membership_basis, eligibility_reason |
| `benchmark` | benchmark_id, session, available_at | level or period_return, return_basis, currency, calendar_id |
| `calendar` | calendar_id, session | open_at, close_at, session_type, calendar_version |

`period` means the pair of start and end dates for flows or the ending date for a balance. `valid_from` is inclusive and `valid_to` is exclusive. An absent end is open-ended as known at the selected cutoff. Version effective intervals so future changes cannot alter an earlier membership decision.

### Initial financial inputs

The following are candidate US GAAP mappings. Verify the definition and scope against the filing. Similar labels can refer to different accounting concepts.

| Internal field | Candidate source concept or derivation | Period and unit |
| --- | --- | --- |
| `revenue` | `RevenueFromContractWithCustomerExcludingAssessedTax` or reviewed revenue concept | Flow, USD |
| `net_income` | `NetIncomeLoss` with ownership scope retained | Flow, USD |
| `operating_income` | `OperatingIncomeLoss` | Flow, USD |
| `equity` | `StockholdersEquity` with consistent ownership scope | Instant, USD |
| `assets` and `liabilities` | `Assets` and `Liabilities` | Instant, USD |
| `cash` | `CashAndCashEquivalentsAtCarryingValue` | Instant, USD |
| `receivables` | `AccountsReceivableNetCurrent` | Instant, USD |
| `operating_cash_flow` | `NetCashProvidedByUsedInOperatingActivities` | Flow, USD |
| `shares_outstanding` | Reviewed shares outstanding at a dated instant | Instant, shares |
| `market_cap` | Reviewed issuer-level value or consistent share-class aggregation | As of decision, USD |

The initial quality metrics need matched income and equity definitions and comparable beginning and ending equity. Growth requires comparable periods. Earnings yield requires consistent earnings and capitalization scopes. The collection-delay scenario also needs a cash-flow reconciliation and an approved cash-flow-sensitive metric. Leave unsupported inputs unavailable.

For flows, record quarterly, year-to-date or annual duration. Derive a standalone quarter from cumulative figures only when fiscal periods, scope, units and restatement basis agree. Keep parent record IDs and derive availability from the latest parent. Never sum overlapping flows. Use reported fiscal boundaries, including non-calendar years.

## 4. Point-in-time selection

For a decision timestamp `T`, apply these operations to a pinned snapshot.

1. Filter every versioned input to `available_at <= T`. Select the latest eligible version of each logical record before testing its effective interval. Resolve same-time conflicts using documented revision order or quarantine them.
2. Resolve the universe, designated securities and peer classifications effective at T. Use only accounting periods ended by T. For each issuer, metric, fiscal period and compatible scope, select the latest eligible disclosure.
3. Build trailing values only from non-overlapping eligible observations. Select the latest completed market session whose price was available by T. Apply a documented maximum age per field. Block real-data activation of metrics lacking a freshness policy.
4. Apply the approved data requirements across all active metrics. Report exclusions before normalization. Freeze the eligible peer group for each sensitivity experiment.
5. Save the selected record IDs, cutoff, snapshot ID, calendar and methodology version with the run. Historical execution uses later prices only for fills and realized outcomes.

Use a verified public release timestamp when known. With only a filing date, assign availability at the next regular session's open after that date and record `next_session_fallback`. If there is no defensible availability date, quarantine the fact for historical use. Preserve the distinction between reconstructed publication history and a snapshot genuinely captured in real time.

### Amendment test

A synthetic issuer ends its fiscal year on December 31, 2024. It publishes revenue of USD 100 million on February 14, 2025 at 18:00 UTC and amends it to USD 96 million on April 4 at 15:00 UTC.

| Decision cutoff in UTC | Eligible annual revenue from that period |
| --- | ---: |
| 2025-01-31 21:00 | Unavailable |
| 2025-02-14 17:59 | Unavailable |
| 2025-02-14 18:00 | 100,000,000 |
| 2025-04-04 15:00 | 96,000,000 |

A later snapshot containing both filings must reproduce the February value when replaying the February cutoff.

## 5. Validation and failure behavior

| Check | Required behavior |
| --- | --- |
| Zero, null or invalid denominator | Preserve source values. Apply the formula's validity rule and emit a reason code. |
| Missing active metric or stale observation | Exclude the affected company under the initial complete-input policy. Return coverage by factor. |
| Fewer than two eligible peers | Return `insufficient_peers`. Do not emit a comparative score. |
| Invalid units, duplicated conflicting records or incompatible accounting scope | Quarantine affected rows with their provenance. |
| Broken accounting identities | Check assets against liabilities and compatible total equity, including relevant interests. Reconcile cash movements on the same basis. Flag unresolved differences beyond approved rounding tolerances. |
| Price gaps, mergers or missing delisting proceeds | Apply the configured execution policy. Block affected return calculations if no defensible treatment exists. Never silently sell at a fabricated price. |
| Incomplete membership history | Label every affected run and export `restricted_sample`. Report missing dates and securities. |
| Missing partition or checksum mismatch | Reject publication or refuse the affected snapshot. Keep the previous valid snapshot available. |
| Provider outage | Retry transient errors within budget. Serve a previous snapshot only with its actual date and freshness warning. |

### Corporate actions and returns

The initial ledger uses raw tradable prices and explicitly processes share changes and cash distributions. Record the split ratio orientation, dividend eligibility and payment date. If a total-return series is used for a comparison, do not apply those distributions twice. Use the same basis and date range for benchmark and strategy. A missing next-session fill leaves a visible unresolved trade under the execution policy.

### Scenario integrity fixture

For a synthetic issuer, begin with cash 30, receivables 20, other assets 50, liabilities 40 and equity 60. Delay collection of 5 with unchanged revenue and expenses. Cash becomes 25, receivables 25 and total assets remain 100. With opening cash 20, baseline operating cash flow 10 and all other cash movements zero, simulated operating cash flow becomes 5. Both closing cash and the balance sheet reconcile. Disallow shifts producing negative cash under this policy. Never overwrite the baseline.

## 6. Snapshot publication and run records

Use separate paths for raw inputs, immutable datasets and generated results.

```text
data/raw/<provider>/<retrieval_id>/
data/snapshots/<snapshot_id>/manifest.json
data/snapshots/<snapshot_id>/<dataset>/year=<year>/part-*.parquet
data/current.json
runs/<run_id>/request.json
runs/<run_id>/manifest.json
runs/<run_id>/result.json
```

A single ingestion process writes a staging directory, validates it and publishes a manifest with schema version, creation time, coverage, file checksums, counts, exclusions and source metadata. Atomically replace the current pointer only after all checks pass. A failed refresh leaves the old pointer intact. Readers use independent DuckDB connections against immutable files. Redis carries job references. Workers write to isolated run directories and publish outputs atomically.

### Derived data

| Record | Minimum contents |
| --- | --- |
| Strategy | Strategy ID, methodology version, active factors, weights, normalization, peer policy, exclusions, tie policy |
| Ranked row | Baseline ID, security ID, rank, raw inputs, normalized factors, weighted points, composite, reason codes |
| Sensitivity result | Baseline ID, sampling policy, seed, bounds, requested and accepted draws, rejects, top-k frequency, quantiles, completion state |
| Scenario or breakpoint | Issuer, baseline ID, driver, units, constraints, attempted values, verification status, reconciliation, scores and ranks before and after |
| Backtest | Decision IDs, execution timestamps, security IDs, share quantities, cash movements, prices, fees, benchmark, return basis, coverage notes |

Every run manifest includes the canonical request, input manifest reference and checksums, selected universe, as-of time or range, methodology ID, code commit, dependency lock identifier, random seed if used, model version if used, warnings and output checksums. Preserve parent IDs for chained runs. An expired snapshot produces `snapshot_unavailable`.

## 7. Acceptance and ownership

- **Development** implements readers and schema validation. CI checks the amendment example, tie handling, shuffled rows, invalid units, duplicate ingestion, corporate actions and pinning a snapshot during a refresh.
- **Finance** reconciles the pilot against original filings. Review at least one annual report, quarterly report and amended observation, plus one known corporate action. Record the accession, observed value, unit and reason for any discrepancy.
- **DevOps** verifies read-only mounts, backup and restoration, access controls and retry behavior. Store secrets outside logs and fixtures. Define retention by provider rights and published replay window.
- **Both leads** sign off on metric mappings, tolerances, stale-data limits and permitted use before enabling each production data profile. CI continues to use synthetic fixtures without external credentials.
