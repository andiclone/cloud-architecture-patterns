# Blueprint 02: Contract-First API Development & Testing (OpenAPI 3.0)

> **Related Decision:** [ADR-0002: Enforce Contract-First API Governance with OpenAPI 3.0](../../adrs/0002-contract-first-openapi.md)  
> **Reference Contract:** [`openapi.yaml`](./openapi.yaml)

## Problem Statement

When backend teams write endpoints first and generate documentation afterward ("code-first"), API contracts silently drift, breaking frontend, mobile, and partner integrations late in the release cycle. Teams also remain blocked waiting for backend code to merge before starting client development.

This blueprint establishes **OpenAPI 3.0 as the single source of truth**, gated in CI before implementation code ships.

---

## Contract-First CI/CD Workflow

```mermaid
flowchart LR
    Edit["1. Update openapi.yaml<br>Pull Request"] --> Lint["2. Contract Lint<br>Redocly OpenAPI 3.0"]
    Lint --> Diff{"3. Breaking change<br>detected?"}
    Diff -->|Yes| Block["Block PR<br>Require vNext or deprecation"]
    Diff -->|No| Gen["4. Generate Artifacts<br>Types, SDKs, Mock Server"]
    Gen --> Parallel["5. Parallel Development<br>Frontend vs Backend"]
    Parallel --> Verify["6. Provider Contract Tests<br>Runtime response validation"]
    Verify --> Deploy["7. Release to Production"]
```

---

## Enforcement Gates

| Stage | Tooling Example | What It Guarantees |
| --- | --- | --- |
| **Schema & Style Lint** | Redocly CLI / Spectral | Valid OpenAPI 3.0 syntax, mandatory `operationId`, security schemes, error responses, and naming standards. |
| **Breaking-Change Diff** | `oasdiff` | Blocks field removals, narrowed enums, or new required parameters on active major versions. |
| **Mocking & Codegen** | Prism + `openapi-typescript` | Consumers build against deterministic mocks and strongly typed DTOs on day one. |
| **Provider Verification** | Schemathesis / Vitest + OpenAPI validator | Proves the live backend strictly obeys every status code, header, and schema (`additionalProperties: false`). |

---

## Contract Design Standards Applied in `openapi.yaml`

* **Strict payload boundaries:** `additionalProperties: false` on request and response schemas prevents silent schema drift and mass-assignment bugs.
* **Standardized errors (RFC 7807):** Every `4xx` response returns `application/problem+json` using a shared `ProblemDetails` schema.
* **Built-in resilience & observability:** Write endpoints enforce `Idempotency-Key` headers, rate-limited responses include `Retry-After`, and every response returns `X-Correlation-ID`.
* **Backward-compatible evolution:** Only additive changes (optional fields, new endpoints) are permitted within a major version (`/v2`); breaking changes require a version bump and deprecation window.

---

## Local Verification

Validate the reference specification directly from the repository root:

```bash
npx --yes @redocly/cli lint blueprints/02-contract-first-openapi/openapi.yaml
```