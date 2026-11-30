# Day 61 – Spring AI and ChatClient (OPTIONAL Spring AI POC)

**Optional extension:** This day is outside the mandatory 120-hour MVP. It adds 2 hours and does not require MCP, RAG, embeddings or a vector database.

## 35 minutes of focused reading

- **TARGETED · 10 min** — [Spring AI Introduction](https://docs.spring.io/spring-ai/reference/index.html): Model integration and configuration.
- **DEEP · 25 min** — [Spring AI ChatClient](https://docs.spring.io/spring-ai/reference/api/chatclient.html): System/user prompts and synchronous model calls.

## 75 minutes of implementation

Create a minimal Spring Boot QA service and perform one LLM call with synthetic audit context. Use a separate Spring Boot QA service, not a supplier repository. Check current framework versions and model compatibility. Restrict tool execution to approved isolated workers.

## 10 minutes for progress and Definition of Done

A reproducible, authenticated call with synthetic data; actual response and cost/limitations recorded. Record actual commands, test results and evidence in `progress.md`.

## Copy-ready daily Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md and roadmap/day-61.md.
Implement only this optional Spring AI proof of concept: Create a minimal Spring Boot QA service and perform one LLM call with synthetic audit context.
Use synthetic data and least privilege; isolate all tool execution. Verify compatibility, run real tests when possible and report limitations accurately.
Update progress.md and stop before pushing or merging for human approval.
```
