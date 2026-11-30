# Agentic QA Governance

Independent supplier software quality and architecture assurance. **Learning bootstrap only**, not a working QA platform.

## Start here

1. Read [GOALS.md](GOALS.md), [AGENTS.md](AGENTS.md), [PLANS.md](PLANS.md).
2. Follow [65 daily Markdown tasks](roadmap/README.md): 60 core days + five **optional** Spring AI days. Each day: **35 min reading, 75 min implementation and review, 10 min notes**.
3. After bootstrap PR review, start [Day 001](roadmap/day-001.md). Create the supplier app in a **separate GitHub repository**, not in this governance repository.
4. Log actual test results in [progress.md](progress.md).

## Planned independent repositories

- `agentic-qa` (this repository): governance, policies, independent tests, evals, evidence and roadmap.
- `supplier-order-service`: clean/faulty Java Spring Boot order and inventory lab.
- `supplier-payment-service`: contract, timeout and idempotency lab.
- `supplier-portal`: minimum UI for Playwright E2E.
- `spring-ai-qa-service`: **optional** custom Java agent POC.

The latter four are **planned**, not assumed to exist. Keep supplier code/read access separate from independent QA governance. No production data or secrets, no unisolated execution of untrusted code. MCP and RAG are **not prerequisites**.
