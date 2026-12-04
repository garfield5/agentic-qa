# Agentic QA Governance

Independent supplier software quality and architecture assurance. **Learning bootstrap only**, not a working QA platform.

## Start here

1. Read [GOALS.md](GOALS.md), [AGENTS.md](AGENTS.md), [PLANS.md](PLANS.md).
2. Follow [85 daily Markdown tasks](roadmap/README.md): 60 core days + five **optional** Spring AI days + 20 **optional** Architecture Intelligence days. Each day: **35 min reading, 75 min implementation and review, 10 min notes**.
3. Read the [governance scope](docs/governance-scope.md) and [target architecture](docs/architecture.md). Use the [daily workflow](docs/codex-workflow.md) for the assigned day.
4. Maintain the [evidence-backed architecture inventory](docs/architecture-inventory.md), [traceability matrix](docs/traceability.md) and [architecture-review skill](.agents/skills/architecture-review/SKILL.md).
5. Record actual validation results and human review status in [progress.md](progress.md).

## Repositories

- `agentic-qa` (this repository): governance, policies, independent tests, evals, evidence and roadmap.
- [`supplier-order-service`](https://github.com/garfield5/supplier-order-service): existing Java Spring Boot Order Service for the synthetic lab.

### Planned repositories

- `supplier-payment-service`: contract, timeout and idempotency lab.
- `supplier-portal`: minimum UI for Playwright E2E.
- `spring-ai-qa-service`: **optional** custom Java agent POC.
