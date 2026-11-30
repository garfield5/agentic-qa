# Day 65 – Evaluation + ADR (OPTIONAL Spring AI)

**Outside the 120-hour core MVP** (+2 hours). Neither MCP nor RAG is required.

## 35 perc reading

- [Spring AI Observability](https://docs.spring.io/spring-ai/reference/observability/) — Observability: 15 perc tracing.
- [Demystifying Evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — Evals: 20 perc graders, trials.

## 75 perc implementation

Compare Spring AI POC vs baseline agent on same synthetic benchmark. Use a Spring Boot service separate from the supplier code. Validate current framework compatibility. Restrict all tools to allowlisted isolated worker adapters.

## 10 perc progress; DoD

Precision, recall, time and cost comparison plus decision ADR. Record actual results, commit and evidence; update progress.md.

## Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md and roadmap/day-65.md.
Implement only this optional Spring AI proof of concept: Compare Spring AI POC vs baseline agent on same synthetic benchmark.
Use synthetic data and isolate tool execution. Test what can really be tested.
Do not push or merge without human approval. Log evidence and STOP.
```
