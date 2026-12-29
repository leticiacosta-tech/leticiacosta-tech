### Hi, I'm Leticia (Lettie)👋

I audit multi-turn AI agents and build deterministic verification and simulation tools where mathematical invariants—not surface fluency—decide whether code works.

### What I do

- Audit multi-turn LLM and coding-agent execution traces across tool calls, intermediate state, and final outputs to isolate subtle failure modes
- Review and debug AI-generated code in Python, R, and SQL, checking statistical validity, numerical stability, and edge-case handling beyond syntax
- Design golden specifications, weighted rubrics, and adversarial test cases for RLHF, SFT, and AI benchmark quality assurance
- Build vectorized optimization and simulation pipelines in Python (`NumPy`, `SciPy`, `pandas`) backed by automated `pytest` suites and CI

### Optimization & operational data

Before focusing on AI evaluation and data science, I spent over a decade in large-scale demand planning, purchasing, and global travel-retail logistics across high-volume enterprise operations. Working under real inventory constraints taught me how easily clean-looking code or analytical queries fail on boundary conditions, skewed distributions, and silent business rules—a lens I apply directly when stress-testing AI systems.

### Projects

 - **[agentic-ops-orchestrator](https://github.com/leticiacosta-tech/agentic-ops-orchestrator)** ![Tests](https://github.com/leticiacosta-tech/agentic-ops-orchestrator/actions/workflows/tests.yml/badge.svg)  
  Containerized **LangGraph** and **FastAPI** tool-calling agent microservice featuring **Pydantic v2** tool contracts, duplicate-call circuit breakers, direct/indirect prompt-injection guardrails, resumable **Human-in-the-Loop (HITL)** approval endpoints, and a 10-scenario deterministic execution-trace evaluation suite.

- **[benchmark-harness-qa](https://github.com/leticiacosta-tech/benchmark-harness-qa)** ![Tests](https://github.com/leticiacosta-tech/benchmark-harness-qa/actions/workflows/ci.yml/badge.svg)  
  Deterministic post-training QA harness executing AST operator-flip mutation testing, float-tolerance and signature checks, canonical test-AST diffing, and trajectory auditing to catch false-positive unit tests, hallucinated completions, and agent reward hacking before SFT/RLHF scoring.

- **[ops-rag-eval](https://github.com/leticiacosta-tech/ops-rag-eval)** ![Tests](https://github.com/leticiacosta-tech/ops-rag-eval/actions/workflows/tests.yml/badge.svg)  
  Containerized **FastAPI** RAG microservice and deterministic evaluation suite fusing **Okapi BM25 + TF-IDF (RRF)** inside a 4-node stateful graph to resolve superseded policy amendments, route cold-chain/hazmat exceptions, enforce out-of-scope abstention, and audit numeric/citation faithfulness.

- **[rlhf-preference-dataset-qa](https://github.com/leticiacosta-tech/rlhf-preference-dataset-qa)** ![Tests](https://github.com/leticiacosta-tech/rlhf-preference-dataset-qa/actions/workflows/tests.yml/badge.svg)  
  Statistical post-training preference dataset QA and curation pipeline (**NumPy**, **SciPy**, **DuckDB SQL**, **Pydantic v2**) combining 64-permutation **MinHash + 4-gram decontamination**, **Krippendorff's $\alpha$** rater reliability pruning, **Mann-Whitney $U$** verbosity-bias diagnostics, and SQL rubric/safety invariant checks.

- **[demand-forecast-api](https://github.com/leticiacosta-tech/demand-forecast-api)** ![Tests](https://github.com/leticiacosta-tech/demand-forecast-api/actions/workflows/tests.yml/badge.svg)  
  Containerized **FastAPI** microservice combining **DuckDB SQL** calendar-spine reconstruction, causal stockout-censoring imputation, and **Quantile HistGradientBoosting** (`P10`/`P50`/`P90`) forecasts evaluated via 4-fold expanding walk-forward S&OP backtesting (`WAPE`, `MASE`, `Bias %`).

- **[retail-demand-inventory-optimization](https://github.com/leticiacosta-tech/retail-demand-inventory-optimization)** ![Tests](https://github.com/leticiacosta-tech/retail-demand-inventory-optimization/actions/workflows/tests.yml/badge.svg)  
  Stochastic 365-day retail SKU simulator modeling seasonal Gamma-Poisson count demand, promotional lifts, stockout censoring, MOQ/case-pack constraints, and lognormal supplier lead times to benchmark dynamic probabilistic safety stock against static spreadsheet rules.

- **[combinatorial-covering-monte-carlo](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo)** ![CI](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo/actions/workflows/ci.yml/badge.svg)  
  High-performance greedy bitmask Set Cover optimizer paired with a memory-bounded, batched `uint8` NumPy Monte Carlo engine ($10^6$ trials) to evaluate subset coverage trade-offs under probabilistic uncertainty.


### Currently building

- **sql-trap-bench** — Deterministic DuckDB benchmark testing whether coding agents respect silent operational rules (fan-out joins, temporal leakage, partial reversals) in analytical SQL and Python, scored against ground-truth tables without an LLM judge

**Stack:** Python, R, SQL, NumPy, SciPy, pandas, Scikit-learn, FastAPI, pytest, LangChain, LangGraph, Docker, Git, BigQuery, GCP

**Domains:** AI benchmark auditing, multi-turn agent evaluation, RLHF & SFT, combinatorial optimization, Monte Carlo simulation, demand forecasting, multilingual data quality (PT/EN/ES)

### Why my background matters

Managing demand planning for a leading global travel retailer—including official licensed stores operated by the company during the Rio 2016 Olympic Games—trained me to test models against hard mathematical and operational constraints. In AI evaluation, that translates into catching solutions that read well in prose or compile cleanly, yet break quantitatively on real-world inputs.

📍 Rio de Janeiro, Brazil
