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