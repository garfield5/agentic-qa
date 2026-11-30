# Day 62 – Structured Output (OPTIONAL Spring AI POC)

**Optional extension:** This day is outside the mandatory 120-hour MVP. It adds 2 hours and does not require MCP, RAG, embeddings or a vector database.

## 35 minutes of focused reading

- **DEEP · 35 min** — [Structured Output](https://docs.spring.io/spring-ai/reference/api/structured-output.html): Typed AuditFinding DTO, JSON schema constraints and validation limitations.

## 75 minutes of implementation

Implement an AuditFinding DTO, parse model output and independently validate cited evidence. Use a separate Spring Boot QA service, not a supplier repository. Check current framework versions and model compatibility. Restrict tool execution to approved isolated workers.

## 10 minutes for progress and Definition of Done

Invalid structured responses and missing/nonexistent evidence are rejected. Record actual commands, test results and evidence in `progress.md`.

## Copy-ready daily Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md and roadmap/day-62.md.
Implement only this optional Spring AI proof of concept: Implement an AuditFinding DTO, parse model output and independently validate cited evidence.
Use synthetic data and least privilege; isolate all tool execution. Verify compatibility, run real tests when possible and report limitations accurately.
Update progress.md and stop before pushing or merging for human approval.
```
