# Goals

**Purpose:** independent buyer-side assurance of supplier source code: architecture compliance, code quality, integration/E2E, performance, security and acceptance criteria. Discover suspected issues with AI, confirm with reproducible deterministic evidence, apply policy gates, require human approval.

**MVP:** build clean/faulty synthetic Spring Boot supplier apps; implement ArchUnit, Testcontainers, Playwright, Pact, k6 and security checks incrementally; benchmark 12 known faults with clean controls across three trials; produce evidence-linked PASS / FAIL / MANUAL REVIEW audit report; onboard a new synthetic supplier repository.

**Non-goals:** MCP server, RAG, vector database, advanced multi-agent framework, model training, self-approving merge, production SaaS. Spring AI is optional after day 60.

**Caution:** all numerical precision/recall/latency thresholds mentioned in the handbook are proposed pilot criteria, not measured results.