# Architecture inventory – living evidence-based record

**Training scaffold:** no service topology is asserted here without direct evidence. Start on Day 003, refine on Days 006, 016 and 056. Source is a pinned, read-only supplier commit.

| Service ID | Repository/commit | Responsibility | REST/event interface | Data owner | Dependency/direction | Status | Evidence path |
|---|---|---|---|---|---|---|---|
| EXAMPLE-ONLY | TBD | TBD | TBD | TBD | TBD | UNKNOWN | TBD |

Status vocabulary:
- **OBSERVED:** directly supported by code/config and file/line or runtime evidence.
- **INFERRED:** reasonable hypothesis; confirmation still required.
- **UNKNOWN:** insufficient evidence.

Do not fabricate Kafka, RabbitMQ, Kubernetes or interservice calls in simple reference apps. Derive C4 and HLD diagrams from confirmed inventory facts and explicitly labeled hypotheses.

## Minimum acceptance
- [ ] Pinned source commit and owner (or UNKNOWN).
- [ ] Traceable interface signatures and dependency directions.
- [ ] Clear distinction between source-derived and AI-inferred facts.
- [ ] Findings cite rule IDs and evidence; no unverified PASS.
