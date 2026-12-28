# FactorForge architecture

**Design version 1.0 · Proposed implementation · December 2026**

FactorForge ranks publicly traded companies using financial statements and market data. It then tests how much each ranking depends on factor weights and financial assumptions. Researchers can run the same analysis from a Python package, a notebook or the FactorForge Studio web application.

This document defines the target architecture for implementation. The examples use synthetic companies. The team has selected the technology stack. The contracts, operating defaults and release gates below are proposed engineering decisions.

## 1. Product boundaries

A useful report answers four questions.

1. Which companies rank highest in the selected peer group on a particular date, and why?
2. How often does each company remain near the top when the user varies the weights?
3. Which plausible change in a company's financial statements would push it below a chosen threshold?
4. How did the same rules perform when replayed using the information available at each historical decision?

The first release targets 50–100 US-listed companies, manual weights, end-of-day prices and quarterly historical simulations. Start with comparable nonfinancial companies. Banks and insurers need separate accounting definitions. Adaptive and hybrid weighting follow the manual baseline. Brokerage integration and automated order execution are outside scope.

A score measures fit to a model. Stability measures sensitivity to a specified set of assumptions. Neither quantity estimates the probability of a positive return.

## 2. System design

Use a single repository and an independently installable Python package. The API and workers import the same version of the package. The web application handles interaction and presentation. The engine owns all calculations.

```mermaid
flowchart TD
    U[Browser] --> W[FactorForge Studio - Next.js]
    W -->|HTTPS and JSON| A[FastAPI]
    A -->|Interactive analysis| E[FactorForge Python package]
    P[Python scripts and notebooks] --> E
    A -->|Publish job ID| R[Redis broker]
    R --> C[Celery workers]
    C --> E
    A --> J[(Run manifests and results)]
    C --> J
    V[SEC filings and market data] --> I[Ingestion process]
    I -->|Publish validated snapshot| S[(Versioned Parquet files)]
    S --> D[DuckDB reader]
    D -->|Point-in-time inputs| E
```

Arrows show calls and data movement. FastAPI resolves a snapshot before submitting work. A worker opens that exact snapshot even if a new one has since been published. Python callers may supply in-memory data directly. The package must pass its tests with no web server, network connection or broker.

### Technology decisions

| Component | Choice | Responsibility and trade-off |
| --- | --- | --- |
| Analysis | Python, Polars, NumPy | Polars prepares labeled tables. NumPy processes batches of weights and scenarios. Keep company and factor IDs alongside arrays to prevent column misalignment. |
| Optimization | SciPy | Search bounded financial scenarios. Ranking has discrete jumps, so verify every candidate by scoring it again. |
| API | FastAPI with Pydantic | Validate requests, expose OpenAPI and serialize results. Keep provider access and calculation code outside route handlers. |
| Web | Next.js, TypeScript, Tailwind CSS, shadcn/ui | Route pages and share accessible controls. Use client components for interactive charts and forms. |
| Visualization | Plotly.js | Support distributions, sensitivity plots and historical curves. Load chart code only on pages that use it. |
| Research storage | DuckDB and Parquet | Query immutable historical snapshots. Coordinate publication through one ingestion process. |
| Background work | Celery and Redis | Run simulations outside HTTP requests. Operate a broker and workers when queued endpoints are enabled. |
| Backtests | Custom Python simulator | Make historical timing and accounting assumptions inspectable. Verify against hand calculations and independent baselines. |
| Later ML | scikit-learn and XGBoost | Compare simple models with boosted trees using the same chronological evaluation splits. |
| Delivery | Docker and GitHub Actions | Build reproducible images, run checks and publish reviewed releases. Hosting remains open. |

## 3. Repository layout and dependencies

```text
FactorForge/
├── engine/
│   ├── pyproject.toml
│   ├── src/factorforge/
│   │   ├── contracts/       # Input, strategy and result types
│   │   ├── data/            # Reader interface and optional DuckDB adapter
│   │   ├── factors/         # Metric registry, transformations and scoring
│   │   ├── robustness/      # Weight sampling and rank distributions
│   │   ├── scenarios/       # Linked accounting changes and checks
│   │   ├── breakpoints/     # Bounded search and candidate verification
│   │   ├── backtesting/     # Calendar, holdings, cash, costs and metrics
│   │   └── models/          # Optional learned weighting policies
│   └── tests/
├── ingestion/               # Provider clients, validation and publication
├── backend/                 # FastAPI routes, schemas, services and job storage
├── workers/                 # Celery tasks calling the engine
├── frontend/                # Next.js app, components and typed API client
├── tests/                   # Shared fixtures, integration and browser tests
├── notebooks/               # Experiments importing the installed package
├── infrastructure/          # Dockerfiles, Compose and operations scripts
├── .github/workflows/       # CI and release workflows
├── docs/
├── CLAUDE.md
└── README.md
```

The dependency direction goes from applications to engine contracts and algorithms. The engine never imports the API, workers, provider clients or web application. Keep ML and local storage adapters optional for callers who supply their own data. Keep generated datasets, secrets, models and run outputs outside source control. Commit only small synthetic or redistribution-approved fixtures.

## 4. Financial data and historical correctness

### Ingestion and publication

1. Fetch filing histories and structured facts from SEC EDGAR. Obtain prices, splits, dividends and delisting information from a market provider with appropriate coverage and usage rights. Keep credentials in the ingestion service.
2. Preserve raw responses where permitted. Record retrieval time, provider, source identifier, schema version and checksum.
3. Map each record to stable issuer and security identifiers. Resolve ticker changes by effective date. Keep share classes separate and declare the security used for each issuer ranking.
4. Standardize units, currency, fiscal period and duration. Distinguish quarterly flows, year-to-date flows and balance-sheet values measured at an instant. Flag ambiguous records.
5. Write new Parquet partitions to a staging directory. Validate uniqueness, accounting identities, coverage and timestamps. Quarantine failed records with reasons.
6. Publish a versioned manifest listing file paths, checksums, coverage and validation results. Atomically update the current snapshot pointer only after validation succeeds. Retain the previous snapshot for rollback.

| Dataset | Required fields or identifiers |
| --- | --- |
| Securities | issuer_id, security_id, ticker, exchange, sector, valid_from, valid_to |
| Facts | issuer_id, metric_id, period_start where relevant, period_end, available_at, filing_id, value, unit, currency where relevant |
| Prices | security_id, session, available_at, close, currency, volume, source |
| Corporate actions | security_id, event_id, type, effective_at, available_at, amount or ratio |
| Universe membership | universe_id, security_id, effective interval, available_at, source |
| Snapshot | snapshot_id, schema_version, created_at, file checksums, coverage, quality report |

### Point-in-time reads

For a decision at time **T**, select the universe effective at T and only records available by T. For each reported period, select the latest eligible version of the fact. Preserve the original filing and later amendments separately. If only a publication date is available, apply a documented conservative next-session rule. Store timestamps in UTC and use the exchange calendar for trading sessions.

For example, a December 31 statement first released on February 15 is unavailable to a January 31 simulation. An April correction cannot change the February result. If historical membership or delisting coverage is incomplete, label the run as a restricted sample and disclose the gap.

Each process opens its own DuckDB connection to read pinned Parquet files. Workers write results under their own run IDs. No worker edits the source snapshot or shares a writable DuckDB file with ingestion.

## 5. Engine interfaces

A caller supplies a validated dataset or a reader implementing the point-in-time contract. Each operation returns structured data, warnings and provenance. The names below define the proposed public Python interface.

| Operation | Inputs | Output |
| --- | --- | --- |
| `score` | Snapshot view, universe, cutoff, strategy | Ranked rows, raw metrics, normalized factors, weighted contributions and exclusions |
| `robustness` | Baseline factor matrix, sampling policy, top-k, seed | Rank distribution, top-k frequency, accepted and rejected sample counts |
| `scenario` | Baseline inputs, issuer, financial changes, accounting policy | Adjusted statements, reconciliation results, score and rank changes |
| `breakpoints` | Baseline, target, permitted changes, bounds, search budget | Verified crossing, search evidence and limitations |
| `backtest` | Historical reader, strategy, dates, execution policy, benchmark | Holdings, trades, costs, return series, drawdowns and diagnostics |

### Scoring contract

Each registered metric declares an ID, required observations, period convention, scoring direction, formula version and invalid-input policy. Register custom metrics through trusted Python code. The public API accepts registered IDs only.

The proposed first scoring policy uses peer-relative percentiles. Orient each metric so a higher score means a better fit. For a peer group of size N greater than one, assign ascending average ranks to ties and scale using `100 × (rank − 1) / (N − 1)`. Average the approved metrics within each factor. Combine factor scores using finite, nonnegative weights summing to one within a tolerance of 0.000001. Sort unrounded scores in descending order. Equal scores share a competition rank, with security ID determining display order.

Require complete inputs for every active metric in the initial policy. Report exclusions and coverage before ranking. Never substitute zero for an absent observation. If fewer than two eligible peers remain, return an insufficient-data result. Keep the comparison group fixed during sensitivity tests and reject scenarios that invalidate a required input.

### Ranking stability

Generate seeded weight variations around a baseline using a named sampling policy. An initial implementation can draw independent uniform offsets within each configured range, reject negative weights, normalize to unit sum and reject draws outside the final bounds. Fix disabled factors at zero. Record the distribution, bounds, seed, accepted count and attempt limit. This procedure need not sample the feasible region uniformly.

For each accepted vector, recompute scores across the same companies. Count ties at the cutoff as included and disclose that more than k companies may qualify. Report top-k frequency, median rank and the 5th–95th percentile rank interval. Return an incomplete status if the sampling budget runs out. With zero accepted samples, return no stability estimate.

### Accounting scenarios and breakpoints

Apply a change to a copy of the source facts. The scenario policy explicitly defines which inputs remain fixed and which accounts must change together. A revenue shock requires a cost assumption. A collection delay requires linked changes to receivables and cash. Reconcile assets against liabilities plus equity and the change in cash against cash flows before rescoring. Record units, tolerances and any assumptions about prices.

Recalculate peer percentiles after changing the target company's inputs. Other companies keep their original financial data, but their ranks can move. Show both the baseline and simulated results.

For a breakpoint, define a test such as “rank falls below the top five.” Start with one variable, bounded changes and a documented grid resolution. Check every grid point in order of distance from the baseline. For multiple variables, scale each change by its approved range before measuring distance. Use SciPy to explore feasible combinations and verify each candidate through the full scenario and ranking pipeline. Return the smallest verified change found, the bounds and the search budget. Distinguish an already failed threshold, no crossing found within the search, and an invalid scenario. Claim a global minimum only with a method that establishes it.

### Custom backtesting and later ML

At each quarterly decision, reconstruct the eligible universe, calculate scores using the cutoff, apply the portfolio policy and simulate execution at the next eligible session under a documented price convention. Track holdings, cash, fees, turnover and delistings. A sample baseline holds an equal-weight top-k basket, including cutoff ties. Factor weights affect ranking. Portfolio weights determine position sizes.

Use a consistent return convention. Avoid counting dividends or splits twice. Compare against a benchmark over identical dates using the same return basis. Persist a trade ledger so balances and performance can be reconstructed. Flag unavailable execution prices and apply an explicit missing-price policy.

For adaptive weighting, fit preprocessing and models on earlier observations with fully realized labels. Evaluate on later dates, excluding training targets whose outcome windows overlap evaluation. Compare equal weights, manual weights and learned weights on identical snapshots. Hybrid mode preserves user constraints. Record the model version, training cutoff and preprocessing parameters. Keep learned weighting disabled until the evaluation protocol is approved.

## 6. HTTP API and job lifecycle

All routes below are relative to `/api/v1`. Use JSON, UTC timestamps, stable IDs and explicit units. Generate TypeScript types from the FastAPI OpenAPI schema and check for drift in CI.

| Method and route | Request | Successful response |
| --- | --- | --- |
| GET `/companies` | Universe, cutoff, optional text filter and cursor | 200 with eligible security IDs, names and pagination |
| GET `/companies/{security_id}` | Snapshot and cutoff | 200 with facts, period labels, provenance and coverage |
| GET `/factors` | Optional methodology version | 200 with registered factors, inputs and directions |
| POST `/score` | Snapshot, universe, cutoff and weights | 200 with baseline ID, ranks, contributions and exclusions |
| POST `/scenarios` | Baseline ID, issuer, policy ID and typed changes | 200 with reconciled changes and revised ranks |
| POST `/robustness` | Baseline ID, sampling policy, top-k, draws and seed | 202 with job ID and status URL |
| POST `/breakpoints` | Baseline ID, issuer, threshold, bounds and budget | 202 with job ID and status URL |
| POST `/backtest` | Snapshot, universe, dates, strategy, execution and benchmark | 202 with job ID and status URL |
| GET `/jobs/{job_id}` | Job ID | 200 with state, progress and result URL when complete |
| GET `/jobs/{job_id}/result` | Job ID | 200 with result and run manifest when complete |

### Worked contract example

The synthetic three-company fixture includes two factors. Their normalized scores are A (100, 0), B (50, 100) and C (0, 50) in value and quality order. The following request uses the same fixture in the SDK and API tests.

```json
{
  "snapshot_id": "demo-v1",
  "universe_id": "demo-three",
  "as_of": "2025-03-31T20:00:00Z",
  "methodology_id": "percentile-v1",
  "weights": {"value": 0.6, "quality": 0.4}
}
```

The abbreviated response shows factor contributions in score points.

```json
{
  "baseline_id": "base-001",
  "snapshot_id": "demo-v1",
  "rankings": [
    {"security_id":"B","rank":1,"score":70,"contributions":{"value":30,"quality":40}},
    {"security_id":"A","rank":2,"score":60,"contributions":{"value":60,"quality":0}},
    {"security_id":"C","rank":3,"score":20,"contributions":{"value":0,"quality":20}}
  ],
  "excluded": [],
  "warnings": []
}
```

For a deterministic robustness test, replay value weights of 0.5, 0.6 and 0.7 with the remaining weight on quality. B ranks first in two of three runs. A takes first place in the third. The top-one frequency for B is 2/3 under these three settings. This test isolates ranking arithmetic from the random sampler.

### Queued work and failures

1. FastAPI validates the request and resolves the baseline to an immutable input manifest. Enforce configured limits on companies, dates, draws and runtime.
2. Persist the job request and enqueue its ID. Accept an idempotency key scoped to the caller and operation. Return the same job for a repeated identical request and reject conflicting reuse.
3. A Celery worker claims the job, loads pinned inputs and runs the package. Retries reuse the seed and input versions. Retry transient failures with bounded backoff. Reject invalid financial inputs without retry.
4. Write output to a temporary path, verify it, then atomically publish the result before reporting success. Multiple deliveries must converge on one committed result.
5. Studio polls the status URL with backoff and fetches the result after success. A failed run shows a reason and a request ID.

Persist job states as `queued → running → succeeded | failed`. Reconcile stale queued or running jobs after a crash using a timeout, retry limit and per-job lock. Redis transports tasks. Durable manifests and outputs live on a shared persistent volume for the initial single-host deployment.

Return stable error codes, a safe message, affected fields and a request ID. Use HTTP 422 for invalid inputs, 404 for unknown resources, 409 for an unfinished result or conflicting key, 429 for exhausted quotas and 503 for unavailable dependencies. A failed queue submission must remain recoverable.

## 7. FactorForge Studio

All views share the selected universe, cutoff, snapshot and strategy. Show those values beside results. Separate editable controls from the last completed run. When settings change, mark existing results as stale and discard responses belonging to superseded requests.

| View | User action | Output |
| --- | --- | --- |
| Dashboard | Reopen a completed run | Coverage, assumptions and links to detailed results |
| Factor Lab | Change weights and apply | Ranked table and contribution bars |
| Equity Screener | Filter and sort ranked companies | Display filters preserve the original ranking universe. Recomputing peers requires an explicit action. |
| Company Explorer | Inspect an issuer | Financial inputs, dates, sources and exclusions |
| Robustness Lab | Select ranges, seed and top-k | Rank distribution and top-k frequency with sample counts |
| Scenario Simulator | Apply a financial shock or search for a breakpoint | Statement changes, reconciliation, threshold and sensitivity plot |
| Backtesting Studio | Submit a dated strategy | Progress, return and drawdown charts, benchmark and trade ledger |

Use shared loading, empty, partial-coverage and error states. Supply a keyboard-accessible table for each chart. Label simulated figures separately from reported observations. Keep financial formulas in the engine and only format returned values in TypeScript.

## 8. Reproducibility and operations

Each completed run stores its normalized request, snapshot ID and checksums, effective universe, cutoff, methodology version, engine commit, dependency lock version, seed where applicable, model ID, warnings and output checksums. A baseline ID resolves to these inputs and the original scoring result. Retain referenced snapshots while results remain reproducible. If a referenced snapshot expires, identify the missing version rather than silently substituting newer data.

### Local and deployed services

Use Docker Compose for the first single-host environment. Run Studio, FastAPI, a Celery worker and Redis as separate services. Run ingestion as a scheduled or manually triggered job. Mount validated snapshots read-only for analysis. Give the publisher write access to the dataset location and give API and worker processes access to the runs volume. Keep the Python SDK usable independently.

Configure provider credentials, data and run paths, broker URL, allowed origins, worker concurrency and job limits through environment settings. Commit an example configuration with placeholders. Keep secrets out of browser bundles, images and logs. Allow only registered operations and validated numeric inputs. Never accept executable formulas, arbitrary filesystem paths or serialized models from clients.

Start in a private development environment. Before public access, enforce authentication, ownership checks on jobs and results, TLS, request limits and provider redistribution permissions. Keep Redis private. For multi-host deployment, move job metadata to a transactional store and publish immutable artifacts to shared object storage.

### Monitoring and recovery

Expose liveness and readiness checks. Distinguish an unavailable queue from an unavailable scoring dataset. Track request latency, queue age, failed runs, rejected scenarios, data freshness and excluded companies. Correlate logs with request, run and snapshot IDs. Avoid logging secrets or full licensed datasets.

Keep a previous working image and snapshot manifest. Restore both if a release changes data compatibility. Verify rollback by replaying the small deterministic scoring fixture.

## 9. Verification and release gates

| Test | Required evidence |
| --- | --- |
| Metric correctness | Independently calculated examples cover positive, zero, negative and missing inputs. |
| Ranking | The three-company fixture reproduces the expected scores, ordering and stability. Shuffled input rows preserve results. |
| Accounting | A collection delay moves the modeled amounts between cash and receivables. Unbalanced scenarios fail before ranking. |
| Breakpoints | A known crossing is found within the declared grid resolution. Impossible cases return no verified crossing. |
| Historical integrity | Adding a later filing, amendment or future membership change leaves earlier decisions unchanged. |
| Backtesting | A hand-calculated ledger reconciles fees, holdings, splits, dividends and cash. No trade precedes signal availability. |
| Reproducibility | SDK, HTTP and worker paths agree for the same manifest within declared numeric tolerances. |
| Job recovery | Duplicate delivery, unavailable broker and worker interruption produce a recoverable state and at most one committed output. |
| Browser | A user can change weights, inspect a ranking, run a stress test and reopen the result. |

GitHub Actions runs Python tests, frontend linting and type checks, OpenAPI compatibility checks, the production frontend build and a container smoke test on pull requests. Use synthetic fixtures in CI. Run provider integration checks separately with controlled credentials. Build tagged release images from a passing commit and verify the deployed scoring fixture.

Benchmark 100 companies, six factors and 10,000 weight draws on documented hardware. Record wall time and peak memory before setting latency targets. Batch draws if necessary. Profile before introducing native extensions.

## 10. Delivery plan and ownership

| Milestone | Lead developer | Finance and DevOps lead | Completion evidence |
| --- | --- | --- | --- |
| 1. Scoring | Package, metric registry and SDK | Approve formulas and independent examples | Offline fixture passes |
| 2. Web workflow | FastAPI, Factor Lab and rankings | Compose and CI | Browser and SDK agree |
| 3. Real data | Readers and historical cutoffs | Provider review and filing reconciliation | Trace a displayed value to its filing |
| 4. Robustness | Sampling, scenario and breakpoint engines | Financial constraints and worker operations | Repeatable sensitivity report |
| 5. Backtesting | Time-aware simulator and comparisons | Ledger review, benchmark and costs | Reconciled historical replay |
| 6. Research extension | Adaptive models and hybrid constraints | Review evaluation assumptions | Out-of-sample comparison against fixed weights |

### Decisions to confirm before real-data release

- **Finance lead** selects the market data provider after reviewing historical coverage, corporate actions, delistings and display rights.
- **Both leads** approve peer groups, exclusions, sample bounds, financial identities, breakpoint tolerances and transaction costs.
- **DevOps lead** selects hosting, retention periods and backup procedures after measuring resource use.
- **Development lead** publishes the first stable SDK and API schemas after the end-to-end fixture passes.

Keep product scope in `PRODUCT_SPEC.md`, equations and modeling assumptions in `FINANCIAL_METHODOLOGY.md`, provider mappings in `DATA_SPEC.md` and task status in `ROADMAP.md`. Record changes to public interfaces or storage guarantees here. When a formula is unresolved, keep that metric unavailable until the team approves its definition.
