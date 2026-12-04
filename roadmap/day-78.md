# Day 78 – SPEC to policy rules (OPTIONAL Architecture Intelligence)

**Extension:** Days 76–80: SPEC-driven Architecture Governance. Outside the mandatory 120-hour core. The 61–65 Spring AI POC remains optional and is **not a dependency**. Use only synthetic systems unless the approved sandbox controls are demonstrably in place.

## 35 minutes of focused reading

- **DEEP · 20 min** — [Evolutionary Architecture](https://evolutionaryarchitecture.com/): Fitness function design.
- **TARGETED · 15 min** — [JSON Schema](https://json-schema.org/): Schema validation and stable IDs.

Read only the specified sections/topics, not every linked page. DEEP means understand and explain the design trade-offs; TARGETED means use the parts required for today's work.

## 75 minutes of Codex-assisted implementation and senior review

**Task:** Derive machine-checkable architecture constraints from SPEC, with rule IDs and scope boundaries.

- Inspect buyer-owned policies and synthetic supplier source at pinned commits; use read-only checkout.
- Maintain [architecture inventory](../docs/architecture-inventory.md) and [traceability](../docs/traceability.md) if relevant. Keep architecture statements evidence-backed and uncertainties explicit.
- Scope implementation to this day only; if tool execution is necessary, require an isolated, resource-limited worker. Do not add mandatory MCP, RAG, vector database, Spring AI or multi-agent orchestration.

## 10 minutes for progress and Definition of Done

- [ ] Every policy links to approved/proposed SPEC IDs with a falsifiable criterion.
- [ ] Commands, run IDs, supplier commits, provenance, independent evidence and limitations are documented (or a real BLOCKED reason recorded).
- [ ] `progress.md` is updated only with verified results; changes proposed as a reviewable PR; no push/merge without approval.

## Copy-ready daily Codex prompt

```text
Read AGENTS.md, GOALS.md, PLANS.md, progress.md, roadmap/day-78.md,
docs/architecture-inventory.md and docs/traceability.md. If needed, read
.agents/skills/architecture-review/SKILL.md.
Today's OPTIONAL Architecture Intelligence task only: Derive machine-checkable architecture constraints from SPEC, with rule IDs and scope boundaries.
Produce evidence-backed artifacts at pinned synthetic supplier commits.
Mark inferred relationships and unexecuted checks as such; preserve existing baseline behavior.
Follow read-only and sandbox restrictions. Record actual validation and the Definition of Done.
Do not start future days, push or merge without human approval. Stop for review.
```
