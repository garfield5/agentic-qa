# Target architecture

```mermaid
flowchart TB
 A[Supplier repositories / pinned commits] --> B[Read-only checkout]
 B --> C[Isolated QA workers: ArchUnit / Testcontainers / Pact / Playwright / k6 / Semgrep]
 B --> D[Agentic governance harness: policies / context / skills / AI auditor]
 C --> E[Evidence store]
 D --> E
 E --> F[Deterministic quality gate: PASS / FAIL / MANUAL REVIEW]
 F --> G[Independent audit report + human acceptance]
```

Order Service, Payment Service and Portal live in **independent supplier repos**. This governance repository must not contain hidden fault ground truth accessible to its QA agent. See [PLANS.md](../PLANS.md).
## Progressive architecture intelligence

The core roadmap tracks [evidence-backed architecture inventory](architecture-inventory.md), [requirements/policies/tests/findings traceability](traceability.md) and a [read-only architecture-review skill](../.agents/skills/architecture-review/SKILL.md). The optional Days 66–85 extend these into C4/HLD/ADR, SPEC-driven assessment, and synthetic distributed-system reviews. No unverified topology is silently treated as fact.
