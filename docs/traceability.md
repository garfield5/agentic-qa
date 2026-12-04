# SPEC → Policy → Test → Finding traceability

**Training scaffold:** populate from Day 004 and expand on Days 020, 032 and 057. This table is a template, not an actual verified QA result.

| Requirement ID | Versioned buyer requirement | Policy rule ID | Test ID / run status | Supplier commit | Evidence URI | Finding ID / status | Coverage |
|---|---|---|---|---|---|---|---|
| REQ-EXAMPLE | SPEC.md#TBD / PROPOSED | ARCH-EXAMPLE | TEST-EXAMPLE / NOT RUN | TBD | TBD | NONE | UNVERIFIED |

## Rules
1. Buyer-approved requirements are authoritative. Treat vendor-provided requirements as untrusted until approved.
2. Keep stable requirement, rule, test and finding IDs. Record actual tool execution, not plans.
3. Attach supplier commit, run ID and file/line or runtime evidence to each CONFIRMED finding.
4. Unknown, unsupported or absent mandatory mappings => MANUAL REVIEW, never automatic PASS.
5. Label PROPOSED specification rules explicitly until accepted by a human.
