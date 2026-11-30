# Daily progress log

| Day | Status | Commit/PR | Reproducible evidence | Blocker/ADR |
|---|---|---|---|---|
| 001 | IN PROGRESS | [Supplier PR #1 (merged)](https://github.com/garfield5/supplier-order-service/pull/1) | Direct Maven verification: 9 passed, 0 failures, 0 errors, 0 skipped | MANUAL REVIEW pending wrapper verification, live PostgreSQL evidence, and human review |

Use NOT STARTED / IN PROGRESS / DONE / BLOCKED. Report only checks actually run.

## Day 001 evidence

- **Supplier revision.** GitHub records the [merge commit `25533cd93790d345df62d1a3f187c077db95c745`](https://github.com/garfield5/supplier-order-service/commit/25533cd93790d345df62d1a3f187c077db95c745). The local supplier checkout was inspected read-only at [feature commit `c3b5add93c0f77bbee3f5ab5c9358174f717ebda`](https://github.com/garfield5/supplier-order-service/commit/c3b5add93c0f77bbee3f5ab5c9358174f717ebda).
- **Direct Maven — VERIFIED.** The original direct Maven 3.9.11 `verify` run on Temurin 21.0.12.1 exited 0 and packaged the JAR. Six controller tests and three service tests passed. The local supplier handoff (`docs/handoffs/day-001.md`) records terminal session `56829` and the Surefire summaries. The run preceded the supplier feature commit, and the original reports were unavailable in the local checkout during closeout. No supplier code was executed during this review. [Exact command and original build output](https://github.com/garfield5/supplier-order-service/pull/1#validation).
- **Maven Wrapper — NOT VERIFIED / FAILED.** Wrapper 3.3.4 pins Maven 3.9.11. The Windows command `call mvnw.cmd -B -ntp -Dmaven.repo.local=target/maven-repository verify` exited 1 with `Cannot start maven from wrapper`. The interactive retry was cancelled with exit 255. No wrapper test run was observed. The POSIX wrapper remains untested. [Supplier validation record](https://github.com/garfield5/supplier-order-service/pull/1#validation).
- **Live PostgreSQL persistence — NOT VERIFIED.** The passing tests used mocks. [Supplier validation record](https://github.com/garfield5/supplier-order-service/pull/1#validation).

### Remaining acceptance criteria

- [ ] Run the Maven Wrapper at the pinned supplier merge commit in an isolated worker. Capture exit 0 and retain the test reports.
- [ ] In an isolated worker with disposable PostgreSQL and synthetic data, create an order through `POST /orders`, confirm the row exists in PostgreSQL, and retrieve the same order through `GET /orders/{id}`.
- [ ] Record the commit SHA, tool and policy versions, worker isolation controls, exact commands, exit codes, run IDs, and report links for the outstanding checks.
- [ ] Record human review of the supplier implementation, dependencies, tests, security boundaries, and architecture before marking Day 001 DONE.
