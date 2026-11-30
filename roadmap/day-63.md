# Day 63 – Tool Calling and Custom Java Tools (OPTIONAL Spring AI POC)

**Optional extension:** This day is outside the mandatory 120-hour MVP. It adds 2 hours and does not require MCP, RAG, embeddings or a vector database.

## 35 minutes of focused reading

- **DEEP · 35 min** — [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html): @Tool, tool registration, input validation and execution boundaries.

## 75 minutes of implementation

Add an allowlisted architecture-test tool backed by an isolated execution worker. Use a separate Spring Boot QA service, not a supplier repository. Check current framework versions and model compatibility. Restrict tool execution to approved isolated workers.

## 10 minutes for progress and Definition of Done

Invalid project IDs, forbidden commands and out-of-scope paths are rejected. Record actual commands, test results and evidence in `progress.md`.

## Copy-ready daily Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md and roadmap/day-63.md.
Implement only this optional Spring AI proof of concept: Add an allowlisted architecture-test tool backed by an isolated execution worker.
Use synthetic data and least privilege; isolate all tool execution. Verify compatibility, run real tests when possible and report limitations accurately.
Update progress.md and stop before pushing or merging for human approval.
```
