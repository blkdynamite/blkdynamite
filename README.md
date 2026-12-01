## Hi, I'm blkdynamite 👋

I build applied AI and data systems: retrieval pipelines, multi-agent workflows, autonomous agents, LLM developer tooling, and causal/ML analytics. I treat evaluation, failure handling and guardrails as part of the design from the start.

### Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**Gio-prompt-optimizer**](https://github.com/blkdynamite/Gio-prompt-optimizer) | Open-source Claude Code plugin that retrieves exact `file:line` spans instead of whole files. Measured **9.8–13.6× fewer input tokens** on FastAPI and Click and **45–89% less context** on verified real coding tasks. 77-query retrieval eval gated in CI. | Python, BM25 + local embeddings, Claude Code hooks |
| [**DER Analytics (Solarproject)**](https://github.com/blkdynamite/Solarproject) | Demand-response M&V for a 2,000-thermostat fleet: ML counterfactual + randomised control group cuts worst-case per-event error from 136% (industry-standard baseline) to 2%. Plus a 300 kW rooftop-solar yield, finance and fault-detection study. | pandas, scikit-learn, DuckDB SQL, pvlib |
| [**rag-eval-lab**](https://github.com/blkdynamite/rag-eval-lab) | Hybrid RAG (BM25 + embeddings fused with RRF), two-stage reranking, cited answers, and an eval harness (recall@k, MRR, nDCG, citation precision, LLM-as-judge faithfulness) with a CI regression gate | Python, NumPy, Claude API |
| [**agent-pipeline**](https://github.com/blkdynamite/agent-pipeline) | LangGraph multi-agent pipeline: planner → parallel writers → editor → parallel judge panel → revise loop, with retries, timeouts, circuit breaker and graceful degradation | LangGraph, Claude API |
| [**browser-agent**](https://github.com/blkdynamite/browser-agent) | Goal-driven web agent: observe → act → verify loop with Claude tool use and Playwright, domain allowlist, human approval for irreversible actions, loop detection | Playwright, Claude API |

Each project ships with automated tests and CI, and the numbers above come from reproducible runs in each repo. The agent projects use deterministic LLM stand-ins in tests, so the agent loops, failure paths and metrics are covered without an API key.

### Toolbox
Python · LangGraph · Anthropic Claude API & Claude Code plugins · Playwright · pandas · scikit-learn · DuckDB/SQL · pvlib · NumPy · pytest · GitHub Actions
