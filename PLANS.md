# Plan: 60 core days + 25 optional days

At two hours per day (35 minutes reading + 75 minutes implementation/review + 10 minutes progress), 60 core days equal **120 study hours**, or 12 weeks at five days per week. Optional Spring AI POC remains Days 61–65 (+10 hours). The separate, optional Architecture Intelligence extension is Days 66–85 (+40 hours). This is a learning and pilot plan, not a production-delivery guarantee.

| Week | Focus | Milestone |
|---|---|---|
| 1 | Agent fundamentals | Order Service and the first reproducible audit |
| 2 | Deterministic governance | ArchUnit and a policy-based quality gate |
| 3 | Integration testing | Independent PostgreSQL and API integration tests |
| 4 | Contract and E2E testing | Payment Service, Portal, contract and E2E coverage |
| 5 | Performance | N+1 analysis, query plans and k6 baseline |
| 6 | Security and sandbox | Explicit trust boundaries and isolated workers |
| 7 | Tool calling | Allowlisted tools and structured output |
| 8 | Harness and state management | Checkpoints, evidence index and recovery |
| 9 | Agent evaluation | Gold set and three-trial benchmark |
| 10 | CI and observability | CI, traces and audit reporting |
| 11 | Orchestration and MCP | Evidence-based decision to defer or introduce MCP |
| 12 | Pilot and handover | New supplier onboarding and go/no-go decision |

## Three cross-cutting capabilities embedded in the 60 core days

1. **Evidence-backed architecture inventory:** initial Order Service on Day 003, layer dependencies Day 006, Payment Service Day 016, unseen supplier onboarding Day 056. Track `OBSERVED`, `INFERRED`, `UNKNOWN` and source citations in [architecture-inventory.md](docs/architecture-inventory.md).
2. **SPEC → Policy → Test → Finding traceability:** stable requirement/rule IDs Day 004, executed Pact/Playwright links Day 020, structured finding schema Day 032 and complete pilot gate Day 057. Track in [traceability.md](docs/traceability.md).
3. **Reusable read-only architecture-review skill:** introduce a first scoped version Day 037, evaluate against blind clean/faulty cases Day 041, re-test during onboarding Day 056. Skill template lives in [SKILL.md](.agents/skills/architecture-review/SKILL.md).

These are part of existing 75-minute exercises, not additional compulsory days. **Architecture Intelligence (Days 66–85) does not depend on completing the optional Spring AI POC (Days 61–65)**; both are outside the 120-hour core.

## Architecture

Supplier source at pinned commit → read-only checkout → **isolated** deterministic testing → AI QA harness investigation → evidence store → policy-based PASS/FAIL/MANUAL REVIEW → independent report → human approval.

## Rules

Each day's Definition of Done gates the next task. The first six weeks may exercise only generated/trusted synthetic fixture apps until sandbox isolation is verified. For real external supplier code, require genuine sandbox isolation from the outset. Do not push or merge automatically. Keep faulty/clean benchmark ground truth inaccessible to the QA agent. Treat MCP, RAG and multi-agent orchestration as optional future choices.
