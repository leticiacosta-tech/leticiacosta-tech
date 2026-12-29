### Hi, I'm Leticia (Lettie)👋

**Applied AI Engineer & Data Scientist | Agentic Workflows, RAG, Forecasting & AI Benchmark QA**

I combine 10+ years of experience in retail demand planning and inventory operations with Python and SQL engineering, machine learning, and LLM quality assurance.

### What I Do

- **Applied AI Engineering** Build and containerize **FastAPI** services, including **LangGraph** tool-calling agents with prompt-injection guardrails and Human-in-the-Loop (HITL) approvals, conflict-aware **Hybrid RAG** pipelines, and **self-healing document extractors** reconciled in SQL.
- **LLM Benchmark & Post-Training QA:** Audit multi-turn agent execution traces, curate **RLHF/DPO/SFT** datasets, and build deterministic code and SQL evaluation suites to catch reward hacking, benchmark leakage, annotator bias, and statistical edge cases.
- **Machine Learning & Forecasting:** Develop time-series **SQL** feature pipelines, probabilistic **Quantile Gradient Boosting** forecasting APIs, vectorized **Monte Carlo** inventory simulators, and post-deployment **Adaptive Conformal** drift monitors.

---

### Featured Projects

#### Applied AI Engineering (Agents, RAG & Structured Extraction)

- **[agentic-ops-orchestrator](https://github.com/leticiacosta-tech/agentic-ops-orchestrator)** ![Tests](https://github.com/leticiacosta-tech/agentic-ops-orchestrator/actions/workflows/tests.yml/badge.svg)  
  Containerized **LangGraph** and **FastAPI** tool-calling agent microservice featuring **Pydantic v2** tool contracts, duplicate-call circuit breakers, direct/indirect prompt-injection guardrails, resumable **Human-in-the-Loop (HITL)** approval endpoints, and a 10-scenario deterministic execution-trace evaluation suite.

- **[ops-rag-eval](https://github.com/leticiacosta-tech/ops-rag-eval)** ![Tests](https://github.com/leticiacosta-tech/ops-rag-eval/actions/workflows/tests.yml/badge.svg)  
  Containerized **FastAPI** RAG microservice and deterministic evaluation suite fusing **Okapi BM25 + TF-IDF (RRF)** inside a 4-node stateful graph to resolve superseded policy amendments, route cold-chain/hazmat exceptions, enforce out-of-scope abstention, and audit numeric/citation faithfulness.

- **[structured-doc-extractor](https://github.com/leticiacosta-tech/structured-doc-extractor)** ![Tests](https://github.com/leticiacosta-tech/structured-doc-extractor/actions/workflows/tests.yml/badge.svg)  
  Containerized **FastAPI**, **Pydantic v2**, and **DuckDB SQL** document extraction microservice featuring cross-field accounting invariants, validator-guided **self-healing** retries (locale decimals, case-packs, allowances, dates), and automated **3-way ERP invoice reconciliation** (`PO × GRN × Invoice`).

#### LLM Benchmark & Post-Training QA

- **[benchmark-harness-qa](https://github.com/leticiacosta-tech/benchmark-harness-qa)** ![CI](https://github.com/leticiacosta-tech/benchmark-harness-qa/actions/workflows/ci.yml/badge.svg)
  Deterministic meta-evaluation and QA framework for LLM coding benchmarks combining **Python AST static analysis**, isolated **mutation testing** (measuring unit-test defect detection rates), and an **agent execution-trace auditor** catching test tampering, process-exit bypasses, and reward hacking.

- **[rlhf-preference-dataset-qa](https://github.com/leticiacosta-tech/rlhf-preference-dataset-qa)** ![Tests](https://github.com/leticiacosta-tech/rlhf-preference-dataset-qa/actions/workflows/tests.yml/badge.svg)  
  Statistical post-training preference dataset QA and curation pipeline (**NumPy**, **SciPy**, **DuckDB SQL**, **Pydantic v2**) combining 64-permutation **MinHash + 4-gram decontamination**, **Krippendorff's $\alpha$** rater reliability pruning, **Mann-Whitney $U$** verbosity-bias diagnostics, and SQL rubric/safety invariant checks.

#### Machine Learning & Forecasting

- **[demand-forecast-api](https://github.com/leticiacosta-tech/demand-forecast-api)** ![Tests](https://github.com/leticiacosta-tech/demand-forecast-api/actions/workflows/tests.yml/badge.svg)  
  Containerized **FastAPI** microservice combining **DuckDB SQL** calendar-spine reconstruction, causal stockout-censoring imputation, and **Quantile HistGradientBoosting** (`P10`/`P50`/`P90`) forecasts evaluated via 4-fold expanding walk-forward S&OP backtesting (`WAPE`, `MASE`, `Bias %`).

- **[drift-conformal-monitor](https://github.com/leticiacosta-tech/drift-conformal-monitor)** ![Tests](https://github.com/leticiacosta-tech/drift-conformal-monitor/actions/workflows/tests.yml/badge.svg)  
  Containerized post-deployment ML observability microservice (**Scikit-learn**, **SciPy**, **DuckDB SQL**, **FastAPI**) pairing multivariate **KS / PSI / Jensen-Shannon** covariate and residual drift detection with online **Adaptive Conformal Inference (ACI)** to preserve 90% interval coverage under volatility and silent concept shifts.

- **[retail-demand-inventory-optimization](https://github.com/leticiacosta-tech/retail-demand-inventory-optimization)** ![Tests](https://github.com/leticiacosta-tech/retail-demand-inventory-optimization/actions/workflows/tests.yml/badge.svg)  
  Stochastic 365-day retail SKU simulator modeling seasonal Gamma-Poisson count demand, promotional lifts, stockout censoring, MOQ/case-pack constraints, and lognormal supplier lead times to benchmark dynamic probabilistic safety stock against static spreadsheet rules.

- **[combinatorial-covering-monte-carlo](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo)** ![CI](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo/actions/workflows/ci.yml/badge.svg)  
  High-performance greedy bitmask Set Cover optimizer paired with a memory-bounded, batched `uint8` NumPy Monte Carlo engine ($10^6$ trials) to evaluate subset coverage trade-offs under probabilistic uncertainty.

### Currently building

- **sql-trap-bench** — Deterministic DuckDB benchmark testing whether coding agents respect silent operational rules (fan-out joins, temporal leakage, partial reversals) in analytical SQL and Python, scored against ground-truth tables without an LLM judge

### Core Stack & Focus Areas

- **Applied AI & Agentic Systems:** `LangGraph`, `LangChain`, Tool-Calling Guardrails, Human-in-the-Loop (HITL) Orchestration, Hybrid RAG (`BM25` + Vector RRF), Self-Healing Structured Extraction
- **LLM Benchmark & Post-Training QA:** Execution-Trace & AST Mutation Auditing, Reward-Hacking Detection, Statistical RLHF/DPO Dataset Decontamination (`MinHash`), Inter-Annotator Reliability ($\kappa$, Krippendorff's $\alpha$)
- **Machine Learning, Drift & Stochastic Modeling:** Python (`Scikit-learn`, `SciPy`, `NumPy`, `pandas`, `Matplotlib`), Quantile Gradient Boosting, Adaptive Conformal Prediction, Covariate & Concept Drift (`KS`, `PSI`, `JSD`), Walk-Forward Backtesting, Monte Carlo Methods, R
- **Data, Backend & Engineering QA:** SQL (`DuckDB`, `PostgreSQL`, `BigQuery`), `FastAPI`, `Pydantic v2`, `pytest`, Docker, Git, GitHub Actions CI


### Why my background matters

Managing demand planning for a leading global travel retailer—including official licensed stores operated by the company during the Rio 2016 Olympic Games—trained me to test models against hard mathematical and operational constraints. In AI evaluation, that translates into catching solutions that read well in prose or compile cleanly, yet break quantitatively on real-world inputs.

📍 Rio de Janeiro, Brazil
