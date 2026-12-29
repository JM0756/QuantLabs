# Financial Methodology — QuantLabs v1.0

**Status:** Proposed Baseline (for Lead Developer & Finance/Accounting Lead sign-off)  
**Methodology ID:** `percentile-v1`  
**Package:** `quantlabs`  
**Universe Scope:** 50–100 U.S.-listed comparable nonfinancial companies (excluding banks, insurers, and REITs)  
**Primary Frequency:** Quarterly rebalancing; end-of-day pricing

---

## 1. Core Factor Taxonomy & Metric Definitions

All metrics are oriented so **higher = better fit** prior to normalization. Where a raw metric is naturally "lower is better" (e.g., `ev_ebitda`, `net_debt_ebitda`, `vol_252d`, `sloan_accruals_ratio`, `dso_change_yoy`), we invert the rank direction so the normalized percentile always follows `100 = best fit, 0 = worst fit`.

### 1.1 Value (`value`)
| Metric ID | Formula | Period Convention | Direction | Invalid / Edge-Case Policy |
| :--- | :--- | :--- | :--- | :--- |
| `fcf_yield` | `TTM Free Cash Flow / Market Cap` | Flow (TTM) / Instant | Higher is better | Exclude if `Market Cap <= 0` or missing. |
| `ev_ebitda` | `Enterprise Value / TTM EBITDA` | Instant / Flow (TTM) | Lower is better | Exclude if `TTM EBITDA <= 0` or `EV <= 0`. |

*Note: `Enterprise Value = Market Cap + Total Debt + Preferred Stock + Minority Interest - Cash & Short-Term Investments`.*

### 1.2 Quality (`quality`)
| Metric ID | Formula | Period Convention | Direction | Invalid / Edge-Case Policy |
| :--- | :--- | :--- | :--- | :--- |
| `roic` | `TTM NOPAT / Avg Invested Capital` | Flow (TTM) / Avg Instant | Higher is better | Exclude if `Avg Invested Capital <= 0`. `NOPAT = TTM EBIT * (1 - effective_tax_rate)`. |
| `gross_margin` | `TTM Gross Profit / TTM Revenue` | Flow (TTM) | Higher is better | Exclude if `TTM Revenue <= 0`. |

*Note: `Invested Capital = Total Debt + Total Equity - Cash & Short-Term Investments`. Average beginning and ending balances across the TTM window.*

### 1.3 Growth (`growth`)
| Metric ID | Formula | Period Convention | Direction | Invalid / Edge-Case Policy |
| :--- | :--- | :--- | :--- | :--- |
| `rev_growth_yoy` | `(TTM Rev_t - TTM Rev_{t-4Q}) / abs(TTM Rev_{t-4Q})` | YoY Flow | Higher is better | Exclude if `TTM Rev_{t-4Q} == 0`. |
| `ebit_growth_yoy` | `(TTM EBIT_t - TTM EBIT_{t-4Q}) / abs(TTM EBIT_{t-4Q})` | YoY Flow | Higher is better | Exclude if `TTM EBIT_{t-4Q} <= 0`. |

### 1.4 Momentum (`momentum`)
| Metric ID | Formula | Period Convention | Direction | Invalid / Edge-Case Policy |
| :--- | :--- | :--- | :--- | :--- |
| `mom_12_1` | `(Price_{t-21d} / Price_{t-252d}) - 1` | Total Return (excl. last month) | Higher is better | Require >= 252 trading sessions of adjusted price history. |

*Note: Uses split- and dividend-adjusted total-return prices. Skipping the most recent ~21 trading days avoids short-term mean reversion.*

### 1.5 Risk Resilience (`risk_resilience`)
| Metric ID | Formula | Period Convention | Direction | Invalid / Edge-Case Policy |
| :--- | :--- | :--- | :--- | :--- |
| `net_debt_ebitda` | `(Total Debt - Cash & Equivalents) / TTM EBITDA` | Instant / Flow (TTM) | Lower is better | Exclude if `TTM EBITDA <= 0`. Negative values (net cash) are valid and score favorably. |
| `interest_coverage` | `TTM EBIT / TTM Interest Expense` | Flow (TTM) | Higher is better | If `Interest Expense == 0` and `EBIT > 0`, cap at `100.0x`. If `Interest Expense == 0` and `EBIT <= 0`, exclude. |
| `vol_252d` | `std(daily_returns_{t-252d..t}) * sqrt(252)` | Annualized Rolling Volatility | Lower is better | Require >= 200 valid return observations in trailing 252-day window. |

### 1.6 Accounting Integrity (`accounting_integrity`)
Rewards earnings backed by real cash flow and flags aggressive accruals or collection stress.

| Metric ID | Formula | Period Convention | Direction | Invalid / Edge-Case Policy |
| :--- | :--- | :--- | :--- | :--- |
| `cash_conversion_ratio` | `TTM Operating Cash Flow / TTM Net Income` | Flow (TTM) / Flow (TTM) | Higher is better | Exclude if `TTM Net Income <= 0`. |
| `sloan_accruals_ratio` | `(TTM Net Income - TTM Operating Cash Flow) / Avg Total Assets` | Flow (TTM) / Avg Instant | Lower is better | Exclude if `Avg Total Assets <= 0`. |
| `dso_change_yoy` | `DSO_t - DSO_{t-4Q}`, where `DSO = (Accounts Receivable / TTM Revenue) * 365` | YoY Days Change | Lower is better | Exclude if `TTM Revenue <= 0`. |

### General Missing-Value & Invalid-Input Rules
- **Never substitute zero** for a missing or undefined observation.
- Under `percentile-v1`, **require complete inputs** for every active metric. Exclude any issuer missing a required input and report the exclusion reason and coverage count before ranking.
- If fewer than **2 eligible peers** remain after exclusions, return an `insufficient_data` result rather than ranking.
- Unresolved formulas remain **unavailable** in the metric registry until explicitly approved here.

---

## 2. Normalization & Composite Scoring (`percentile-v1`)

1. **Peer-Relative Percentile Scaling:**  
   For a valid peer group of size $N > 1$, orient each metric so higher is better, assign **ascending average ranks to ties**, and scale to `[0, 100]`:
   $$\text{Score}_{i,m} = 100 \times \frac{\text{rank}_{i,m} - 1}{N - 1}$$

2. **Factor Aggregation:**  
   Each factor score is the equal-weighted mean of its approved constituent metric percentiles:
   $$F_{i,k} = \frac{1}{|M_k|} \sum_{m \in M_k} \text{Score}_{i,m}$$

3. **Composite Score:**  
   Combine active factor scores using finite, nonnegative manual weights summing to 1 within tolerance $\epsilon = 10^{-6}$:
   $$S_i = \sum_{k} w_k \cdot F_{i,k}, \quad w_k \ge 0, \quad \left|\sum_k w_k - 1\right| \le 10^{-6}$$

4. **Ranking & Tie-Breaking:**  
   Sort unrounded $S_i$ descending. Equal scores share a **competition rank** (e.g., `1, 2, 2, 4`), with `security_id` determining display order only.

---

## 3. Weight Robustness & Factor Fragility (`uniform-offset-v1`)

- **Sampling Procedure:**
  1. Start from baseline weights $w_k$. Fix disabled factors at `0.0`.
  2. Draw independent uniform offsets $\delta_k \sim \text{Uniform}(-\Delta, +\Delta)$ (proposed default $\Delta = 0.15$).
  3. Reject any draw with negative weights.
  4. Renormalize remaining weights to sum to `1.0`.
  5. Reject draws falling outside configured min/max bounds per factor.
  6. Repeat with a **fixed PRNG seed** until `accepted_draws` reaches target (default `10,000`) or `attempt_limit` is exhausted.
- **Reported Outputs:** `top_k_frequency` (ties at cutoff included and disclosed), `median_rank`, `p05_p95_rank_interval`, `accepted_count`, `rejected_count`, `seed`, `bounds`, and `status` (`complete`, `incomplete`, or `no_estimate`).
- **Interpretation Boundary:** Stability measures sensitivity to the specified weight bounds—**never** a probability of positive return.

---

## 4. Accounting-Linked Counterfactual Scenarios

All scenarios mutate a **copy** of the target issuer's source facts while holding peer financials fixed. After applying changes, recalculate peer percentiles across the full universe (ranks of untouched peers may shift).

### Required Reconciliation Checks (Pre-Rescoring)
1. **Balance Sheet Identity:** `|Assets - (Liabilities + Equity)| <= max($1, 0.0001 * Total Assets)`
2. **Cash Flow Reconciliation:** `|(Ending Cash - Beginning Cash) - (CFO + CFI + CFF)| <= max($1, 0.0001 * Total Assets)`

Any scenario failing reconciliation or producing an invalid required metric is **rejected before ranking**.

### Approved Initial Scenario Policies
| Policy ID | User Input | Linked Accounting Propagation |
| :--- | :--- | :--- |
| `revenue_shock` | `% change in Revenue` | `Revenue *= (1 + x)`. COGS scales at baseline gross margin (or user-supplied variable cost %); EBIT updates; Tax scales at effective tax rate (`21%` fallback if undefined); Net Income flows to **Retained Earnings** and **Cash** (via CFO). |
| `collection_delay` | `Δ DSO (days)` | `ΔAR = (TTM Revenue / 365) * ΔDSO`. **Accounts Receivable** increases by `ΔAR`; **Cash** decreases by `ΔAR` (via CFO working-capital change). Total Assets unchanged. |
| `margin_compression` | `Δ Gross Margin (bps)` | `ΔCOGS = TTM Revenue * (bps / 10,000)`. Reduces Gross Profit, EBIT, Tax (tax shield), Net Income, **Retained Earnings**, and **Cash**. |
| `debt_paydown` | `$ amount` | **Cash** decreases and **Total Debt** decreases by `$ amount`. Annualized Interest Expense updates using effective borrowing rate (`Interest Expense / Total Debt`), flowing through Tax, Net Income, and Retained Earnings. |

---

## 5. Thesis Breakpoint Detection

- **Definition:** Find the minimum plausible change within approved bounds that pushes a target issuer past a threshold (e.g., *"rank drops below Top 5"* or *"composite score < 60"*).
- **1D Search (Initial Baseline):** Uniform grid across approved bounds (default `50` steps). Evaluate candidates in ascending order of distance $|x - x_0|$ from baseline.
- **Multi-Variable Search (Next Stage):** Scale each change by its approved range before measuring distance; explore with `SciPy`, then **verify every candidate** through the full scenario + accounting reconciliation + rescoring pipeline.
- **Outcome Classifications:** `verified_crossing`, `already_failed`, `no_crossing_found`, `invalid_scenario`.
- Only claim a **global minimum** when the method mathematically establishes it.

---

## 6. Point-in-Time Backtesting Assumptions

- **Information Cutoff ($T$):** Only facts with `available_at <= T` are visible. If only a filing date is available, apply a conservative next-session lag (`available_at = filing_date + 1 trading session`).
- **Execution Timing:** Quarterly decisions computed using information at close of session $T$ execute at the **next eligible trading session's close** (configurable to open).
- **Portfolio Policy (Baseline):** Equal-weight Top-$k$ basket (ties at cutoff included). Rebalanced quarterly.
- **Transaction Costs:** Default `10 bps` (`0.10%`) one-way (commission + slippage) for liquid U.S. nonfinancials.
- **Corporate Actions:** Total-return series handling splits and dividends once (no double counting).
- **Benchmark:** Equal-weight or cap-weight basket of the **exact same eligible universe** over identical dates and return basis.
- **Sample Disclosure:** If historical universe membership or delisting coverage is incomplete, label the backtest output as `restricted_sample` and disclose the survivorship-bias limitation.

---

## 7. Open Decisions for Team Sign-Off

- [ ] Confirm effective tax rate fallback (`21%` statutory vs. trailing 3-year average) for `roic` and `revenue_shock`.
- [ ] Confirm `interest_coverage` cap (`100.0x`) for debt-free companies with positive EBIT.
- [ ] Confirm whether `ebit_growth_yoy` excludes companies with prior-period negative EBIT or uses an alternate rule.
- [ ] Approve default `uniform-offset-v1` weight perturbation bound (`Δ = 0.15`) and draw count (`10,000`).
- [ ] Approve `10 bps` one-way transaction cost assumption for backtesting baseline.
