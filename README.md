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

- **[combinatorial-covering-monte-carlo](https://github.com/leticiacosta-tech/combinatorial-covering-monte-carlo)** — Greedy bitmask Set Cover optimizer paired with a batched `uint8` NumPy Monte Carlo engine (`1,000,000` trials) to evaluate match-rate distributions across constrained covering designs `C(v, k, t)`. Analytically cross-checked against the exact hypergeometric distribution, with `12` `pytest` unit tests on GitHub Actions CI.

### Currently building

- **ops-rag-eval** — Containerized FastAPI, PostgreSQL, and LangGraph RAG pipeline over conflicting operational policies, featuring a deterministic evaluation layer that scores retrieval precision, citation faithfulness, and numerical hallucination rates.

- **sql-trap-bench** — Deterministic DuckDB benchmark testing whether coding agents respect silent operational rules (fan-out joins, temporal leakage, partial reversals) in analytical SQL and Python, scored against ground-truth tables without an LLM judge

**Stack:** Python, R, SQL, NumPy, SciPy, pandas, Scikit-learn, FastAPI, pytest, LangChain, LangGraph, Docker, Git, BigQuery, GCP

**Domains:** AI benchmark auditing, multi-turn agent evaluation, RLHF & SFT, combinatorial optimization, Monte Carlo simulation, demand forecasting, multilingual data quality (PT/EN/ES)

### Why my background matters

Managing demand planning for a leading global travel retailer—including official licensed stores operated by the company during the Rio 2016 Olympic Games—trained me to test models against hard mathematical and operational constraints. In AI evaluation, that translates into catching solutions that read well in prose or compile cleanly, yet break quantitatively on real-world inputs.

📍 Rio de Janeiro, Brazil
