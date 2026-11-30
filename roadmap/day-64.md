# Day 64 – Advisors and Context Engineering (OPTIONAL Spring AI POC)

**Optional extension:** This day is outside the mandatory 120-hour MVP. It adds 2 hours and does not require MCP, RAG, embeddings or a vector database.

## 35 minutes of focused reading

- **DEEP · 30 min** — [Spring AI Advisors](https://docs.spring.io/spring-ai/reference/api/advisors.html): Advisor chains and contextual instruction injection.
- **REFERENCE · 5 min** — [Spring AI ChatClient](https://docs.spring.io/spring-ai/reference/api/chatclient.html): Advisor registration and client invocation syntax.

## 75 minutes of implementation

Add a versioned corporate-policy context advisor that selects only relevant rules. Use a separate Spring Boot QA service, not a supplier repository. Check current framework versions and model compatibility. Restrict tool execution to approved isolated workers.

## 10 minutes for progress and Definition of Done

The run records rule IDs, source versions and provenance for every injected rule. Record actual commands, test results and evidence in `progress.md`.

## Copy-ready daily Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md and roadmap/day-64.md.
Implement only this optional Spring AI proof of concept: Add a versioned corporate-policy context advisor that selects only relevant rules.
Use synthetic data and least privilege; isolate all tool execution. Verify compatibility, run real tests when possible and report limitations accurately.
Update progress.md and stop before pushing or merging for human approval.
```
