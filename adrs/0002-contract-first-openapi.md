# ADR-0002: Enforce Contract-First API Governance with OpenAPI 3.0

- **Status:** Accepted
- **Date:** 2026-11-27
- **Context Owner:** Application Architecture

## Context

Multiple frontend, mobile, and B2B teams consume shared domain APIs during our microservices modernization. Code-first development repeatedly caused unannounced breaking changes, inconsistent error shapes, and integration bottlenecks discovered only in staging environments.

## Decision

We will adopt a **contract-first workflow** anchored on **OpenAPI 3.0.3** specifications stored alongside service blueprints:

1. API changes must be proposed, reviewed, and linted in `openapi.yaml` before implementation code is merged.
2. CI pipelines will automatically run OpenAPI linting and breaking-change detection on every pull request.
3. Client types and mock servers will be generated from the approved spec to unlock parallel frontend/backend delivery.
4. Provider tests will assert runtime responses against the OpenAPI contract, using RFC 7807 (`application/problem+json`) for all error payloads.

## Alternatives Considered

| Option | Pros | Cons | Why Rejected / Chosen |
| --- | --- | --- | --- |
| **Code-First (Annotations / Auto-gen)** | Fast initial prototyping for solo teams. | Implementation leaks into public API; breaking changes discovered late; clients blocked until backend ships. | **Rejected** — fails under multi-team parallel delivery. |
| **Contract-First with OpenAPI 3.0 (Chosen)** | Industry-standard REST ecosystem; rich linting, diffing, mocking, and codegen tools; clear governance gate. | Requires upfront design discipline and CI enforcement to prevent spec-vs-code drift. | **Chosen** — aligns with RESTful gateway architecture and partner integrations. |
| **Consumer-Driven Contracts Only (Pact)** | Strong verification of exact consumer expectations. | Higher broker operational overhead; does not replace public API design documentation for external partners. | **Rejected as primary** — can complement OpenAPI later for high-churn internal service meshes. |

## Consequences

### Positive
- Frontend and backend teams work in parallel from day one using generated mocks and types.
- Breaking changes are caught automatically in pull requests rather than staging or production.
- Consistent headers (`Idempotency-Key`, `X-Correlation-ID`) and RFC 7807 errors reduce client handling logic.

### Trade-offs & Risks
- **Upfront design friction:** Small tweaks require editing the YAML spec before coding.
- **Spec-to-code drift:** Without runtime contract tests, the server implementation can diverge from `openapi.yaml`.

### Mitigations
- Keep contract pull requests small and run automated Redocly linting in GitHub Actions (`.github/workflows/validate.yml`).
- Mandate provider contract validation tests in CI so any response mismatch fails the service build.