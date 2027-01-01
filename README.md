### Hi, I'm Leticia (Lettie)👋

**Applied AI Engineer & Data Scientist | Agentic Workflows, RAG, Forecasting & AI Benchmark QA**

I bring 10+ years of experience in retail demand planning and inventory operations with Python and SQL engineering, machine learning, and LLM quality assurance.

### What I Do

- **Applied AI Engineering:** Build AI applications and agents using FastAPI and LangGraph, integrating tools, structured data extraction, and human approval workflows.
- **LLM Benchmark & Post-Training QA:** Evaluate AI agents and coding models by reviewing execution traces, testing generated code, and identifying issues in accuracy, reliability, and edge cases.
- **Machine Learning & Forecasting:** Develop forecasting models, statistical simulations, and monitoring tools for demand planning and data-driven decision-making.

---

### Featured Projects

#### Applied AI Engineering (Agents, RAG & Structured Extraction)

- **[agentic-ops-orchestrator](https://github.com/leticiacosta-tech/agentic-ops-orchestrator)** ![Tests](https://github.com/leticiacosta-tech/agentic-ops-orchestrator/actions/workflows/tests.yml/badge.svg)  
 Built an AI agent using **LangGraph** and **FastAPI** tool-calling agent featuring **Pydantic v2** tool contracts, duplicate-call circuit breakers, direct/indirect prompt-injection guardrails, resumable **Human-in-the-Loop (HITL)** approval endpoints, and a 10-scenario deterministic execution-trace evaluation suite.

- **[ops-rag-eval](https://github.com/leticiacosta-tech/ops-rag-eval)** ![Tests](https://github.com/leticiacosta-tech/ops-rag-eval/actions/workflows/tests.yml/badge.svg)  
  Developed **FastAPI** RAG and deterministic evaluation suite fusing **Okapi BM25 + TF-IDF (RRF)** inside a 4-node stateful graph to resolve superseded policy amendments, route cold-chain/hazmat exceptions, enforce out-of-scope abstention, and audit numeric/citation faithfulness.

- **[structured-doc-extractor](https://github.com/leticiacosta-tech/structured-doc-extractor)** ![Tests](https://github.com/leticiacosta-tech/structured-doc-extractor/actions/workflows/tests.yml/badge.svg)  
  Using **FastAPI** and **Pydantic v2**, I built a **DuckDB SQL** document extraction featuring cross-field accounting invariants, validator-guided **self-healing** retries (locale decimals, case-packs, allowances, dates), and automated **3-way ERP invoice reconciliation** (`PO × GRN × Invoice`).

#### LLM Benchmark & Post-Training QA

- **[benchmark-harness-qa](https://github.com/leticiacosta-tech/benchmark-harness-qa)** ![CI](https://github.com/leticiacosta-tech/benchmark-harness-qa/actions/workflows/ci.yml/badge.svg)
  Created a framework for LLM coding benchmarks combining **Python AST static analysis**, isolated **mutation testing** (measuring unit-test defect detection rates), and an **agent execution-trace auditor** catching test tampering, process-exit bypasses, and reward hacking.

- **[rlhf-preference-dataset-qa](https://github.com/leticiacosta-tech/rlhf-preference-dataset-qa)** ![Tests](https://github.com/leticiacosta-tech/rlhf-preference-dataset-qa/actions/workflows/tests.yml/badge.svg)  
  Developed a pipeline to validate preference datasets (**NumPy**, **SciPy**, **DuckDB SQL**, **Pydantic v2**) combining 64-permutation **MinHash + 4-gram decontamination**, **Krippendorff's $\alpha$** rater reliability pruning, **Mann-Whitney $U$** verbosity-bias diagnostics, and SQL rubric/safety invariant checks.

- **[sql-ast-eval-auditor](https://github.com/leticiacosta-tech/sql-ast-eval-auditor)** ![CI](https://github.com/leticiacosta-tech/sql-ast-eval-auditor/actions/workflows/ci.yml/badge.svg)  
  Deterministic **Text-to-SQL** benchmark auditor combining **sqlglot** AST static analysis (read-only gating, anti-pattern linting, and point-in-time temporal filter guards) with multi-fixture **SQLite** execution equivalence across `NULL` and zero-row edge cases.

- **[llm-judge-calibration-kit](https://github.com/leticiacosta-tech/llm-judge-calibration-kit)** ![CI](https://github.com/leticiacosta-tech/llm-judge-calibration-kit/actions/workflows/ci.yml/badge.svg)  
  Vectorized **NumPy** statistical calibration toolkit for **LLM-as-a-Judge** evaluators featuring Rogan-Gladen prevalence debiasing, stratified bootstrap confidence intervals, Cohen's Kappa agreement, and pairwise `(A, B)` / `(B, A)` position and verbosity bias audits.
  

#### Machine Learning & Forecasting

- **[demand-forecast-api](https://github.com/leticiacosta-tech/demand-forecast-api)** ![Tests](https://github.com/leticiacosta-tech/demand-forecast-api/actions/workflows/tests.yml/badge.svg)  
  Built a demand forecast **API**  combining **DuckDB SQL** calendar-spine reconstruction, causal stockout-censoring imputation, and **Quantile HistGradientBoosting** (`P10`/`P50`/`P90`) forecasts evaluated via 4-fold expanding walk-forward S&OP backtesting (`WAPE`, `MASE`, `Bias %`).

- **[drift-conformal-monitor](https://github.com/leticiacosta-tech/drift-conformal-monitor)** ![Tests](https://github.com/leticiacosta-tech/drift-conformal-monitor/actions/workflows/tests.yml/badge.svg)  
 Developed a monitoring service to detect changes in model performance (**Scikit-learn**, **SciPy**, **DuckDB SQL**, **FastAPI**) pairing multivariate **KS / PSI / Jensen-Shannon** covariate and residual drift detection with online **Adaptive Conformal Inference (ACI)** to preserve 90% interval coverage under volatility and silent concept shifts.

- **[retail-demand-inventory-optimization](https://github.com/leticiacosta-tech/retail-demand-inventory-optimization)** ![Tests](https://github.com/leticiacosta-tech/retail-demand-inventory-optimization/actions/workflows/tests.yml/badge.svg)  
  Created a retail inventory simulator to test demand, stockout, and replenishment scenarios. Considering 365-day retail SKU simulator modeling seasonal Gamma-Poisson count demand, promotional lifts, stockout censoring, MOQ/case-pack constraints, and lognormal supplier lead times to benchmark dynamic probabilistic safety stock against static spreadsheet rules.

- **[combinatorial-covering-monte-carlo](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo)** ![CI](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo/actions/workflows/ci.yml/badge.svg)  
  Implemented a Monte Carlo-based optimizer to evaluate test coverage under uncertainty (greedy bitmask Set Cover optimizer paired with a memory-bounded, batched `uint8` NumPy)

### Currently building

- **sql-trap-bench** — Deterministic DuckDB benchmark testing whether coding agents respect operational rules (fan-out joins, temporal leakage, partial reversals), scored against ground-truth tables without an LLM judge

### Core Stack & Focus Areas

- **Applied AI & Agentic Systems:** `LangGraph`, `LangChain`, Tool-Calling Guardrails, Human-in-the-Loop (HITL) Orchestration, Hybrid RAG (`BM25` + Vector RRF), Self-Healing Structured Extraction
- **LLM Benchmark & Post-Training QA:** Execution-Trace & AST Mutation Auditing, Reward-Hacking Detection, Statistical RLHF/DPO Dataset Decontamination (`MinHash`), Inter-Annotator Reliability ($\kappa$, Krippendorff's $\alpha$)
- **Machine Learning, Drift & Stochastic Modeling:** Python (`Scikit-learn`, `SciPy`, `NumPy`, `pandas`, `Matplotlib`), Quantile Gradient Boosting, Adaptive Conformal Prediction, Covariate & Concept Drift (`KS`, `PSI`, `JSD`), Walk-Forward Backtesting, Monte Carlo Methods, R
- **Data, Backend & Engineering QA:** SQL (`DuckDB`, `PostgreSQL`, `BigQuery`), `FastAPI`, `Pydantic v2`, `pytest`, Docker, Git, GitHub Actions CI


### Why my background matters

Working in demand planning for a leading global travel retailer—including official licensed stores operated by the company during the Rio 2016 Olympic Games—gave me experience working with complex data, business rules, and operational constraints. In AI evaluation, this experience helps me identify solutions that read well in prose or compile cleanly, yet fail when tested with real-world data.

📍 Rio de Janeiro, Brazil
