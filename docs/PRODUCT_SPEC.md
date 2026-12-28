# QuantLabs | Product specification

**Version 1.0 · Proposed first release · Owners: Development and Finance**

QuantLabs helps people understand why a company ranks highly and what would change that conclusion. Users compare publicly traded companies, inspect the financial evidence behind each score, vary their assumptions and replay the same rules on historical data. The standalone Python engine and the Studio web application produce the same results.

## 1. The decision a user can investigate

A researcher finds that a company ranks second among 20 peers. They want to know whether its position depends on one unusually favorable metric, their choice of weights or a financial assumption that could change next quarter. QuantLabs keeps the original result visible while they test each explanation separately.

A successful session ends with a reproducible statement such as the following.

> In this synthetic example, B ranked first with 60% on value and 40% on quality. It stayed first in two of three weight settings. Increasing the value weight to 70% put A ahead.

The report identifies the tested settings and peer group. Two wins in three tests describe ranking sensitivity only. They give no estimate of the probability of making money.

## 2. Users and success criteria

| User | Task | Evidence of success |
| --- | --- | --- |
| First-time researcher | Understand why two companies rank differently | Trace the difference to factor contributions and the underlying observations without writing code |
| Finance or accounting analyst | Challenge a reported result | Change one financial assumption, inspect linked accounts and see a reconciled comparison |
| Quantitative researcher | Test sensitivity and historical behavior | Repeat an experiment with identical inputs and compare results against a fixed baseline |
| Developer | Integrate the analysis into another application | Install the package and reproduce the Studio result from a local fixture without starting any service |

## 3. First-release scope

The first release targets a private research application covering 50–100 US-listed nonfinancial companies where comparable records are available. Start with one ranking security per issuer, end-of-day market observations, USD financial statements and quarterly historical decisions. Display the actual eligible count on every run. A smaller dataset remains useful as a labeled pilot.

| Capability | First release | Later research |
| --- | --- | --- |
| Scoring | Manual nonnegative weights, factor contributions and peer-relative ranks | Adaptive and user-constrained hybrid weights |
| Robustness | Reproducible weight variations, top-k frequency and rank distributions | Compare alternative sampling models and market regimes |
| Financial scenarios | At least one reconciled accounting shock with an active scoring metric | Multi-period projections and simultaneous shocks |
| Breakpoints | Bounded one-variable search with an explicit resolution | Constrained multivariable search |
| Backtesting | Quarterly replay, costs, benchmark and inspectable ledger | Wider historical universes and learned strategies |
| Delivery | Installable Python package, versioned REST API and QuantLabs Studio | Hosted team accounts, monitoring and scheduled alerts |

The factor catalog covers value, quality, growth, momentum, risk resilience and accounting integrity. Begin with value, quality and growth. Only enable a factor after its inputs, direction, edge cases and independent examples are approved. The release targets useful coverage over a fixed metric count.

The application provides research and simulation. Live trading, brokerage connections, personalized buy or sell directives, intraday execution and guarantees of predictive performance are outside scope.

## 4. User journey and functional requirements

The IDs below connect product behavior to the [delivery roadmap](roadmap.md). The [data specification](data_spec.md) defines availability rules and reproducible inputs.

### QL-01 · Select the comparison group

- Choose a dated universe, an information cutoff and a data snapshot. Look up companies by ticker or name. Disambiguate share classes using a stable security ID.
- Show requested, eligible and excluded companies, together with reasons for exclusions. Clearly label synthetic, restricted and historical datasets.
- Looking up one company opens its position in a named peer group. A standalone company view may show raw metrics. Ranking requires at least two eligible peers.

**Acceptance.** A user can see why a company was excluded. A display filter leaves existing ranks unchanged. Changing the comparison group explicitly creates a new baseline.

### QL-02 · Build and explain a baseline

In Factor Lab, users select factors and assign percentages totaling 100%. Provide an equal-weight shortcut. Show the total and validation errors before submission. Store the applied configuration separately from draft edits.

Display rank, composite score, factor scores and points contributed by each factor. Selecting a contribution reveals its metric inputs, units, reporting period, source and publication time. Describe reverse-scored metrics in plain language. Preserve full precision for calculations.

**Acceptance.** For the example in section 6, Studio, the API and Python agree on B's score and rank. Changing a weight marks the old result as stale until the user applies the change. Earlier responses cannot overwrite newer results.

### QL-03 · Test weight sensitivity

Keep the underlying facts, cutoff, methodology and peers fixed. Let users specify the top-k cutoff, variation bounds, draw count and seed. Display a rank distribution, median rank, 5th–95th percentile interval and top-k frequency. Include accepted draws, rejected draws and the sampling rule.

**Acceptance.** Replaying the same manifest reproduces the distribution. Explain cutoff ties. A run with zero valid draws reports no estimate. A partial run shows the actual denominator and a visible warning.

### QL-04 · Change a financial assumption

Select an issuer and a supported scenario. Show what is held fixed, permissible ranges, units and the accounts affected. Present baseline and simulated values side by side. Keep the original filing unchanged.

For the first scenario, model a delay in collecting receivables. Under the proposed policy, the delayed amount reduces cash and operating cash flow and increases receivables. Show how a cash-flow-based metric responds. A ranking can stay unchanged even when the underlying financial value moves.

**Acceptance.** The simulated statements reconcile. The engine refuses unsupported changes, impossible balances or invalid active metrics and explains the problem. It recomputes peer percentiles for a valid scenario.

### QL-05 · Find a ranking breakpoint

Users choose an issuer, a threshold such as leaving the top five, one financial driver, permitted bounds and a step size. Show the smallest verified change found on the tested grid, the last passing value, the first failing value and the affected factors.

**Acceptance.** Distinguish a threshold already breached, a verified crossing, a completed search with no crossing in range, an incomplete search and an invalid scenario. Never imply the tested point is the exact continuous minimum.

### QL-06 · Replay historical decisions

Choose a historical window, strategy, benchmark, top-k selection rule, cost assumptions and execution convention. Use information available at each decision. Display holdings, turnover, costs, cumulative returns, drawdowns and a ledger of simulated transactions.

**Acceptance.** Each simulated trade traces to an earlier decision and a dated input snapshot. Changing later filings cannot change earlier decisions. Incomplete membership or delisting history produces a restricted-sample label that stays attached to the run.

### QL-07 · Reproduce and inspect a run

Each completed run has an ID, configuration, versioned inputs, code version, timestamp and warnings. Studio can reopen results within the retention window. The SDK can replay them given the same authorized inputs. Show queued, running, failed and completed states for long operations.

**Acceptance.** The user can distinguish an expired input from an application failure. Reopening a run never silently substitutes newer financial data.

## 5. Studio navigation

| View | Primary action | Key output |
| --- | --- | --- |
| Dashboard | Reopen a run | Date, scope, status, coverage and warnings |
| Factor Lab | Apply weights | Ranked companies and contribution chart |
| Equity Screener | Filter and compare rows | Sortable table preserving the baseline ranks |
| Company Explorer | Inspect a score | Input facts and filing references |
| Robustness Lab | Vary weights | Rank distribution and top-k frequency |
| Scenario Simulator | Apply a change or find a breakpoint | Linked financial changes, reconciliation and threshold evidence |
| Backtesting Studio | Replay the strategy | Benchmark comparison, drawdown plot and ledger |

These views can share routes and panels. Keep the active date, peer group and dataset label visible. Pair interactive charts with keyboard-accessible tables. Use text alongside color for errors and status. Every view handles empty data, missing coverage, loading and failed requests.

## 6. Shared acceptance example

The `demo-v1` snapshot and `demo-three` universe contain the following **synthetic, already normalized** factors. This fixture checks the ranking logic independently of financial formulas.

| Security | Value | Quality | Value points at 60% | Quality points at 40% | Total | Rank |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| B | 50 | 100 | 30 | 40 | 70 | 1 |
| A | 100 | 0 | 60 | 0 | 60 | 2 |
| C | 0 | 50 | 0 | 20 | 20 | 3 |

Replay value weights of 50%, 60% and 70%, putting the balance on quality. The winners are B, B and A. This is a deterministic acceptance test. A separate seeded test verifies the sampling implementation.

## 7. Release decision

The two leads review the evidence for QL-01 through QL-07. A working release must reproduce the example, trace a real observation to its filing, demonstrate a reconciled scenario and breakpoint, and replay a hand-checked ledger. Record coverage restrictions and failed tests with the release. A positive strategy return is never a release condition.

Before enabling public access, verify data display rights, user isolation, resource limits and retention policy. Keep the private pilot available for approved datasets while external distribution remains undecided.
