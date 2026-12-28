# QuantLabs | Development roadmap

**Planning baseline 1.0 · Two-person team · Proposed work, pending repository verification**

The first release should let a researcher rank real companies, test the assumptions behind those rankings and replay the rules against dated evidence. Each milestone ends with a demonstration the other teammate can reproduce. Use this file for sequencing and GitHub issues for individual assignments.

## 1. Ownership and sequence

| Role | Primary responsibilities | Reviews |
| --- | --- | --- |
| Janav, development lead | Python package, quantitative algorithms, data readers, API, Studio and automated tests | Data contracts, infrastructure changes and numerical constraints |
| Finance and DevOps lead | Metric definitions, hand calculations, data-provider review, accounting scenarios, CI and deployment | Financial interpretation, historical timing, reconciliations and benchmark assumptions |
| Both | Product scope, methodology changes, pilot eligibility and release decision | Review each other's evidence before closing a milestone |

Build the baseline first. Start provider research and deployment planning in parallel. Keep infrastructure limited to what the active milestone needs.

| Milestone | Depends on | Product coverage | Demonstration |
| --- | --- | --- | --- |
| M0 · Project setup | Existing design | Shared conventions | Clean checkout and documented decisions |
| M1 · Core scoring | M0 | QL-01, QL-02 | Offline SDK ranks synthetic peers |
| M2 · Interactive baseline | M1 | QL-01, QL-02, QL-07 | Studio and SDK return the same scores |
| M3 · Real financial data | M1, provider review | QL-01, QL-07 | Trace a score to the filing available on a chosen date |
| M4 · Robustness and scenarios | M2 and M3 for integration | QL-03 through QL-05, QL-07 | Explain how a ranking changes and verify a breakpoint |
| M5 · Historical replay | M3, M4 for comparisons | QL-06, QL-07 | Reconcile a dated ledger and benchmark |
| M6 · Private release | M1–M5 | QL-01 through QL-07 | A second user reproduces a saved analysis |
| M7 · Adaptive research | M6 and sufficient historical coverage | Research extension | Document walk-forward comparisons and limitations |

M1–M5 follow the first five delivery stages in `ARCHITECTURE.md`. M6 adds a private release check before the research extension in M7. Read [product_spec.md](product_spec.md) for user-visible acceptance criteria and [data_spec.md](data_spec.md) for the source and dataset contracts.

## 2. Milestones and exit checks

### M0 · Prepare the repository

- [ ] **Development** Inspect the existing tree and reconcile project naming. Use QuantLabs, `quantlabs` for the Python import and the exact lowercase filenames of these three documents. Check case-sensitive references in `ARCHITECTURE.md` and `CLAUDE.md`.
- [ ] **Finance and DevOps** Start a metric register with inputs, units, direction, invalid cases and one hand calculation per metric. Compare provider history, adjustment rules, licensing and costs.
- [ ] **Both** Assign the first issues and record assumptions in the relevant specification. Label unapproved formulas as experimental. Keep them out of real-company scoring.

**Exit check.** Both teammates can identify the first fixture, who approves the metric definitions and which work can proceed offline. Missing vendor access does not block the synthetic build.

### M1 · Deliver an offline scoring package

- [ ] **Development** Create `engine/pyproject.toml`, `engine/src/quantlabs/` and tests. Configure uv, Ruff and Pytest. Verify installation in a clean environment.
- [ ] **Development** Implement typed records, an in-memory reader, a metric registry and a public scoring entry point. Use Polars for labeled data and NumPy for numerical operations.
- [ ] **Finance** Supply independent expected results for earnings yield, return on equity, operating margin and revenue growth where approved. Include zero denominators, negative earnings and missing observations.
- [ ] **Development** Implement direction-aware average-rank percentiles, factor aggregation, validated manual weights, unrounded totals, deterministic ranking, exclusions and contribution reporting.
- [ ] **DevOps** Run lint and offline tests in GitHub Actions. Keep secrets and external data out of pull-request tests.

**Exit check.** Run the three-company example in the product spec and a second raw-observation fixture with 10–20 fictional issuers. Expect B 70, A 60 and C 20 on the normalized example. Test ties, invalid weights, missing inputs, duplicate IDs, row order and contribution sums. Save a runnable demo and test commands in the README.

### M2 · Connect the engine to Studio

- [ ] **Development** Expose `GET /companies`, `GET /companies/{security_id}`, `GET /factors` and `POST /score` under `/api/v1`. Return a baseline ID, cutoff, snapshot, explanations and warnings. Derive TypeScript contracts from OpenAPI.
- [ ] **Development** Build a Next.js Factor Lab with TypeScript, Tailwind CSS, shadcn/ui and Plotly.js. Add a sortable screener, company detail view and accessible table alternatives.
- [ ] **DevOps** Add Docker Compose for Studio and FastAPI. Document environment variables, health checks and local startup.
- [ ] **Finance** Review how the interface explains weights, point contributions, dates and exclusions to a first-time user.

**Exit check.** Change value weight from 60% to 70% and quality from 40% to 30%. A overtakes B. A stale response cannot overwrite the new result. A display filter preserves rank. Browser, API and SDK agree on the same inputs.

### M3 · Publish the first real snapshot

- [ ] **Finance** Select a 10-issuer pilot with comparable statements and review a market-data candidate. Record permitted storage, display and redistribution uses. Keep the pilot private pending confirmation.
- [ ] **Development** Implement SEC and price adapters, stable issuer/security identities, effective-dated membership, fiscal periods and publication-time selection. Preserve corrections separately.
- [ ] **Development** Stage validated Parquet files, query through DuckDB and pin each run to a versioned manifest. Ensure failed publication leaves the previous snapshot available.
- [ ] **Finance and DevOps** Reconcile selected observations, test recovery and document incomplete historical coverage. Expand toward 50–100 eligible companies only after pilot review.

**Exit check.** Trace a rendered factor to the original filing and market observation. Demonstrate that the February decision retains the original revenue after the April amendment in the data spec. Show how missing records and restricted histories appear in Studio.

### M4 · Deliver the three robustness features

Run the SDK experiments against fixtures while M3 is in progress. Integrate with real data once M3 passes.

#### M4a · Weight sensitivity

- [ ] **Both** Define one versioned sampling policy with bounds, seed, attempt budget, top-k and tie rules.
- [ ] **Development** Batch the simulation and calculate top-k frequency, median and percentile intervals. Report rejected draws and incomplete runs.
- [ ] **DevOps** Introduce Celery and Redis with durable run manifests, job status, retry limits and duplicate-delivery tests. Keep short scoring calls synchronous.

**Exit check.** The fixed three-setting test returns B first twice and A first once. A separate fixed-seed test reproduces its results. Zero accepted draws returns no estimate.

#### M4b · Accounting scenarios

- [ ] **Finance** Define the collection-delay policy in the data spec and approve a cash-flow-sensitive factor. Supply one balanced case and one invalid case.
- [ ] **Development** Propagate changes to linked accounts, check reconciliation and rescore the frozen peer group. Add baseline and scenario comparisons in Studio.

**Exit check.** A delayed collection of 5 changes cash from 30 to 25, receivables from 20 to 25 and operating cash flow from 10 to 5. Assets remain 100. Show the resulting factor change and explain any unchanged rank.

#### M4c · Thesis breakpoints

- [ ] **Both** Choose one driver, rank threshold, permitted range and step size. Prepare a fixture with a known crossing.
- [ ] **Development** Search the grid in increasing distance from the baseline. Rescore and verify candidates. Return the nearest verified crossing on that grid with its last passing neighbor. Reserve SciPy multivariable experiments for later.

**Exit check.** Reproduce the crossing by submitting the returned shock through the scenario endpoint. Also demonstrate an already-breached threshold, invalid input, exhausted budget and no crossing in range.

### M5 · Validate with historical replay

- [ ] **Finance** Specify benchmark, calendar, top-k policy, transaction costs, missing prices, cash, corporate actions and delistings. Create a hand-calculated ledger covering at least two rebalance dates.
- [ ] **Development** Build the custom quarterly simulator. Determine each decision using eligible records and apply the agreed next-session execution convention. Expose holdings, fills, costs, returns, turnover and drawdowns.
- [ ] **Both** Compare equal and manual weights using the same dates, universe and cost policy. Keep any robustness-based selection rule separately versioned.
- [ ] **DevOps** Verify job recovery and the retention of manifests, ledgers and snapshot references.

**Exit check.** Reconcile trades, cash and final value to the independent ledger. A future amendment cannot alter an earlier decision. Include a split and dividend test and show a restricted-sample warning when membership coverage is incomplete.

### M6 · Release the private pilot

- [ ] **Development** Finish report navigation, run history, loading and error states. Verify package installation without web dependencies. Publish SDK examples and API contracts in the repository.
- [ ] **DevOps** Run the full CI suite, container smoke test, backup and rollback test. Measure wall time and peak memory for 100 companies, six factors and 10,000 draws using a labeled fixture if needed.
- [ ] **Finance** Audit a complete report and confirm that scores, scenarios, simulated returns and limitations are distinguishable.
- [ ] **Both** Record actual coverage, supported factors, known defects and reproducibility evidence. Decide whether remaining limitations restrict the pilot.

**Exit check.** A second teammate starts from a clean checkout, reproduces a run from its manifest and explains the ranking and its breakpoint. Unresolved provider rights, access isolation or resource controls block public distribution. Record smaller-than-target coverage explicitly.

### M7 · Evaluate adaptive and hybrid weighting

- [ ] **Both** Specify the target, forecast horizon, evaluation dates, costs, baselines and decision criteria before inspecting holdout results.
- [ ] **Development** Implement chronological splits and training-only preprocessing. Remove training labels overlapping the evaluation window. Compare scikit-learn baselines and XGBoost using identical data windows.
- [ ] **Finance** Review turnover, sensitivity, sector concentration and failure periods. Check that hybrid policies honor user constraints.
- [ ] **Both** Publish an experiment report including negative results, uncertainty and limitations. Keep experimental models disabled by default until reviewed.

**Exit check.** A teammate can reproduce the comparison and identify whether learned weighting adds useful evidence. Inconclusive results are valid research outcomes.

## 3. First GitHub issues

| Issue | Owner | Depends on | Evidence to attach |
| --- | --- | --- | --- |
| Set up the package and offline CI | Development + DevOps | M0 naming decisions | Clean install and passing smoke test |
| Define the first four metrics | Finance | None | Worked examples and edge cases |
| Create normalized and raw fixtures | Both | Approved definitions for raw fixture only | Expected results calculated independently |
| Build scoring and explanations | Development | Package and normalized fixture | Tests and demo output |
| Check vendor coverage and rights | Finance and DevOps | None | Comparison sheet with gaps and restrictions |
| Connect the first Studio workflow | Development | Stable scoring contract | Browser demonstration and SDK comparison |

Close an issue when the reviewer can reproduce its evidence. Record the exact test command, fixture or snapshot ID, and any deviations from the specification. Keep unchecked milestones open until verified.
