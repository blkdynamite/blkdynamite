## Hi, I'm blkdynamite 👋

I build applied AI systems: retrieval pipelines, multi-agent workflows and autonomous agents. I treat evaluation, failure handling and guardrails as part of the design from the start.

### Featured AI projects

| Project | What it shows | Stack |
|---|---|---|
| [**rag-eval-lab**](https://github.com/blkdynamite/rag-eval-lab) | Hybrid RAG (BM25 + embeddings fused with RRF), two-stage reranking, cited answers, and an eval harness (recall@k, MRR, nDCG, citation precision, LLM-as-judge faithfulness) with a CI regression gate | Python, NumPy, Claude API |
| [**agent-pipeline**](https://github.com/blkdynamite/agent-pipeline) | LangGraph multi-agent pipeline: planner → parallel writers → editor → parallel judge panel → revise loop, with retries, timeouts, circuit breaker and graceful degradation | LangGraph, Claude API |
| [**browser-agent**](https://github.com/blkdynamite/browser-agent) | Goal-driven web agent: observe → act → verify loop with Claude tool use and Playwright, domain allowlist, human approval for irreversible actions, loop detection | Playwright, Claude API |

Every project runs **offline in CI**: deterministic stand-ins replace the LLM in tests, so the agent loops, failure paths and metrics are covered without an API key. Real model calls use structured outputs, reasoning-effort control and refusal fallbacks.

### Toolbox
Python · LangGraph · Anthropic Claude API (tool use, structured outputs, prompt caching) · Playwright · NumPy · pytest · GitHub Actions
