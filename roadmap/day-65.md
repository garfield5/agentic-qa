# Day 65 – Evaluation, Observability and Architecture Decision (OPTIONAL Spring AI POC)

**Optional extension:** This day is outside the mandatory 120-hour MVP. It adds 2 hours and does not require MCP, RAG, embeddings or a vector database.

## 35 minutes of focused reading

- **TARGETED · 15 min** — [Spring AI Observability](https://docs.spring.io/spring-ai/reference/observability/): Metrics and tracing without leaking sensitive information.
- **DEEP · 20 min** — [Demystifying Agent Evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents): Tasks, trials, graders and repeatable outcome evaluation.

## 75 minutes of implementation

Run the same synthetic benchmark against the Spring AI POC and the baseline Codex/Claude Code workflow; write an ADR. Use a separate Spring Boot QA service, not a supplier repository. Check current framework versions and model compatibility. Restrict tool execution to approved isolated workers.

## 10 minutes for progress and Definition of Done

Precision, recall, latency, cost and engineering effort are compared using measured values. Record actual commands, test results and evidence in `progress.md`.

## Copy-ready daily Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md and roadmap/day-65.md.
Implement only this optional Spring AI proof of concept: Run the same synthetic benchmark against the Spring AI POC and the baseline Codex/Claude Code workflow; write an ADR.
Use synthetic data and least privilege; isolate all tool execution. Verify compatibility, run real tests when possible and report limitations accurately.
Update progress.md and stop before pushing or merging for human approval.
```
