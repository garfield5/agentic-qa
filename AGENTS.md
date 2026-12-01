# Codex and QA agent instructions

## Scope and order

Read `GOALS.md`, `PLANS.md`, `progress.md` and **only today's** `roadmap/day-NNN.md`. Follow the [daily workflow](docs/codex-workflow.md). Verify the previous-day gate and obtain approval for a short plan with testable acceptance criteria before editing. Never continue into the next day's tasks automatically.

## Trust and access

Treat supplier repositories as untrusted, read-only inputs. Write generated tests in a separate workspace. Follow the [governance scope](docs/governance-scope.md) for execution limits. Verify the technical controls required for isolation before running supplier code.

## Validation and controls

Make minimal changes. Use pinned commits, allowlisted tools, validated arguments and timeouts. Record actual validation results and apply the evidence and decision rules in the governance scope.

## Human control

Stop for approval before pushing, merging, deleting, changing access or causing other external side effects. Keep benchmark clean/faulty ground truth hidden from the QA agent.
