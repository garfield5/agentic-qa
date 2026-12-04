---
name: architecture-review
description: Read-only architecture and integration review grounded in pinned source commits, buyer policies and independent test evidence.
---

# Architecture Review Skill – training scaffold

**Status:** to be implemented/validated on Day 037; not yet a tested review skill. Follow AGENTS.md and docs/governance-scope.md.

## Inputs
- Buyer-approved versioned specifications, architecture policies, rule IDs and scope.
- Supplier source at **pinned commit**, read-only, always untrusted.
- Relevant source paths and optional test reports; never hidden benchmark answer keys.

## Procedure
1. Check permitted scope, least privilege and available isolation; no supplier source modifications.
2. Inventory observable services, controllers, repositories, interfaces, persistence boundaries and dependencies with file/line evidence.
3. Assess applicable layer rules, cross-service data ownership, coupling, interoperability, retries and idempotency; if absent or unknown, say so.
4. Invoke only allowlisted deterministic tests in an approved isolated worker, when authorized. Never claim an unexecuted test passed.
5. Emit each finding with requirementId, ruleId, supplierCommit, evidenceUri, status SUSPECTED/CONFIRMED, severity, explanation and proposed reproduction.
6. Cross-check with docs/architecture-inventory.md and docs/traceability.md. Describe contradictions and limitations.
7. Request human review of acceptance; do not auto-merge or make final governance decisions.

## Definition of Done
- Source citations and stable policy IDs support each finding.
- All invented/unverifiable topology is removed or labeled INFERRED.
- Measured precision/recall and citation validity are evaluated on Day 041, with hidden clean/faulty labels.
