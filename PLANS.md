# Plan: 60 core days + optional 5

At 2 hours/day (35m reading +75m coding/review +10m progress), 60 core days are **120 study hours** / 12 weeks at 5 days per week. Optional Spring AI POC is another five days/10 hours. Estimates do not guarantee a production platform.

| Week | Focus | Milestone |
|---|---|---|
| 1 | Agent alapok | Order Service és első ismételhető audit |
| 2 | Deterministic governance | ArchUnit + szabályalapú quality gate |
| 3 | Integration testing | Független PostgreSQL/API integrációs tesztek |
| 4 | Contract és E2E | Payment Service + Portal + contract/E2E |
| 5 | Performance | N+1 / query plan / k6 baseline |
| 6 | Security és sandbox | Trust boundary + izolált worker |
| 7 | Tool calling | Allowlist + structured tool adapter |
| 8 | Harness és állapot | Checkpoint + evidence index + recovery |
| 9 | Evaluation | Gold set + háromszori benchmark |
| 10 | CI és observability | CI + trace + audit report |
| 11 | Orchestration és MCP | MCP/multi-agent bevezetési döntés (nem MVP dependency) |
| 12 | Pilot és átadás | Új supplier onboarding és go/no-go |

## Layers

Supplier source at pinned commit → read-only checkout → **isolated** deterministic testing → AI QA harness investigation → evidence store → policy-based PASS/FAIL/MANUAL REVIEW → independent report → human approval.

## Rules

Day's Definition of Done gates the next task. The first six weeks may exercise only generated/trusted synthetic fixture apps until sandbox isolation is verified. Once dealing with external supplier code, require true sandbox isolation from the outset. No automatic push or merge.
