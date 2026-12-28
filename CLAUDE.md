# QuantLabs: project instructions

## Name

The project is **QuantLabs**, the web app is **QuantLabs Studio** and the Python package is `quantlabs`. "FactorForge" is the scrapped initial name. If it turns up in older material, read it as QuantLabs, and never use it in new code, packages, UI or documentation.

## What we are building

A modular, accounting-informed quantitative equity research and **investment thesis robustness** engine for real publicly traded companies.

- **Engine:** reusable, independently installable Python package, usable through a Python SDK or REST API, including from external fintech applications. This is the primary deliverable.
- **QuantLabs Studio:** web app for technical and non-technical users to configure models, run experiments and view results.

It computes financial metrics from historical statements, market data and possibly macro indicators, converts them to comparable factor scores, and combines them into composite scores and relative rankings.

**Initial factors:** Value, Quality, Growth, Momentum, Risk resilience, Accounting integrity.

**Weighting:** *manual* (user sets weights; the baseline, built and validated first), then *adaptive* (statistical/ML estimates from historically available information and market conditions) and *hybrid* (user preferences and constraints, model fills the rest).

**Intended outcomes:** portfolio project, basis for academic research, potential commercial platform.

### Differentiators

Scoring and backtesting are foundations. These three define the project:

1. **Factor fragility analysis:** reproducible simulations over weights and model assumptions. Rank distributions, top-k inclusion frequency, rank percentile intervals, sensitivity and factor dependency.
2. **Financial counterfactual analysis:** hypothetical changes (revenue, operating or interest expense, debt, margins, receivables, cash flows) propagated through linked statements with accounting consistency, then metrics, scores and ranks recalculated.
3. **Thesis breakpoint detection:** inverse optimization for the minimum plausible change that pushes a company past a rank or score threshold, within approved financial constraints and accounting relationships. Verify every breakpoint through the complete scenario and scoring pipeline.

## Team

- **Lead developer (the user):** undergraduate in AI and Finance. Owns architecture, quantitative algorithms, numerics, ML, backend and frontend.
- **Teammate (finance and accounting):** owns financial methodology, accounting validation, data research, DevOps, infrastructure and deployment.

Financial methodology questions need the teammate's approval. Say so when one comes up.

Conceptual reference for modular design and explicit engineering decisions: the lead developer's earlier project, <https://github.com/JM0756/LOB-RL-Market-Maker> (C++ matching engine, pybind11, Gymnasium, PPO). QuantLabs has a different workload and financial objective, so do not copy its design by default.

## Technology stack (selected)

| Area | Choice |
| --- | --- |
| Engine and data | Python, Polars, NumPy |
| Optimization | SciPy |
| Backend | FastAPI, Pydantic |
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui, Plotly.js |
| Storage | DuckDB, Parquet |
| ML | scikit-learn, XGBoost |
| Backtesting | Custom Python engine |
| Background work | Celery, Redis |
| Delivery | Docker, GitHub Actions |

Also acceptable as development utilities: uv, Ruff, Pytest, Playwright, TanStack Query, Jupyter.

Explain the need before adding any other framework or significant dependency. Introduce components only when a milestone requires them.

## Architecture rules

- Modular monorepo. Layout and interfaces are in `docs/ARCHITECTURE.md`.
- All financial and quantitative logic lives in the engine. The frontend only formats returned values.
- The engine never depends on FastAPI, Celery, Next.js or any data provider.
- Keep clear interfaces between data providers, models, storage, API and frontend.
- Factor registries are extensible and weighting methodologies interchangeable.
- Prefer vectorized NumPy and Polars operations where appropriate.
- Reproducibility: deterministic seeds, versioned configurations, data snapshots, experiment metadata. Treat historical datasets as immutable where practical.
- Typed interfaces, explicit validation, meaningful errors, independently testable numerics.
- No premature optimization. C++ or Rust only if profiling shows a need.
- No elaborate abstractions for their own sake.

## Financial and research correctness

- Never invent a financial formula. If methodology is unresolved, name the decision needed and leave the metric unavailable.
- Never replace missing values with zero. Handle invalid denominators and undefined ratios explicitly.
- Preserve financial statement accounting identities.
- No look-ahead bias or data leakage. Respect reporting periods and actual publication timestamps.
- Address survivorship bias in historical universes. Handle corporate actions and restatements.
- Label synthetic data as distinct from real data.
- Keep backtest assumptions realistic and documented.
- Train and evaluate chronologically, and compare advanced models with simple baselines.
- Never present historical performance as a guarantee, or ranking stability as a probability of profit.

## Documentation

| Document | Authority over | State on 2026-12-28 |
| --- | --- | --- |
| `docs/PRODUCT_SPEC.md` | Product scope | Empty |
| `docs/ARCHITECTURE.md` | Technical architecture | Written (design v1.0, "proposed") |
| `docs/FINANCIAL_METHODOLOGY.md` | Approved formulas and quantitative assumptions | Empty |
| `docs/DATA_SPEC.md` | Data contracts and processing | Empty |
| `docs/ROADMAP.md` | Priorities and task status | Empty |

Read the relevant ones before working, and check their current contents rather than relying on this table. If one is missing or empty, say so and continue with work that does not depend on it.

The scoring policy, operating defaults and release gates in `ARCHITECTURE.md` are proposals, not approved methodology. Confirm them before implementing. Until `ROADMAP.md` is written, its section 10 is the provisional delivery plan.

## Workflow

**Before:** read the relevant docs, inspect existing code, understand the change and its dependencies, raise ambiguities and contradictions, and give a short plan.

**During:** stay within the current milestone. Write modular, typed code with meaningful tests. Preserve existing functionality and public interfaces. No unrelated changes.

**After:** run the relevant tests and checks. Report files changed, significant architectural and mathematical decisions, unresolved issues and limitations, and how to run and verify the work independently. Update the affected docs.

The team must be able to explain the work in technical interviews, defend it academically and maintain it independently, so explain the reasoning behind significant choices. Build in small, independently verifiable milestones.

**Never claim tests passed unless they were run. Do not commit, push, deploy or modify remote repositories unless explicitly instructed.**
