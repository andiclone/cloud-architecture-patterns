# Cloud Architecture Patterns & ADRs

[![Validate Architecture Contracts](https://github.com/andiclone/cloud-architecture-patterns/actions/workflows/validate.yml/badge.svg)](https://github.com/andiclone/cloud-architecture-patterns/actions/workflows/validate.yml)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0.3-6BA539?logo=openapiinitiative&logoColor=white)
![Mermaid](https://img.shields.io/badge/Diagrams-Mermaid-FF3670?logo=mermaid&logoColor=white)
![Status](https://img.shields.io/badge/ADRs-MADR%20Format-0A66C2)

A curated collection of anonymized enterprise **architecture blueprints**, **Mermaid reference diagrams**, **Architecture Decision Records (ADRs)**, and **CI-validated OpenAPI 3.0 contracts** covering legacy modernization, contract-first API governance, and defense-in-depth security.

## High-Level Reference Architecture

All three pillars in this repository work together as a single cohesive platform architecture—from edge protection and contract validation through incremental monolith extraction to isolated service datastores and redacted audit trails:

```mermaid
flowchart TB
    Clients["Web, Mobile, Partner, and AI Agent Clients"] --> Edge["Layer 1: Edge and API Gateway<br>TLS 1.3, WAF, Rate Limit, JWT Auth"]

    Contract["OpenAPI 3.0 Contract<br>CI Linted Source of Truth"] -.->|Schema and Header Enforcement| Edge

    Edge -->|Unmigrated legacy routes| Mono["Legacy Monolith"]
    Edge -->|Migrated routes over mTLS<br>Weighted Canary Routing| App["Layer 2: Orders Microservice<br>RBAC, Schema Validation, Idempotency"]

    App --> ACL["Anti-Corruption Layer<br>Legacy Schema Translation"]
    ACL -->|Fallback reads during transition| Mono

    Mono --> LegacyDB[("Legacy Shared DB")]
    App --> NewDB[("Layer 3: Dedicated Service DB<br>Tenant Isolation and Encryption")]

    LegacyDB -.->|CDC Event Sync<br>Transition Phase Only| Bus["Event Bus"]
    Bus -.->|Async Projection| NewDB

    Edge -.->|401 and 429 events| Audit["Centralized Security Audit Log<br>Redacted NDJSON and SIEM"]
    App -.->|Allowed and Denied events| Audit
```

---

## Architecture Blueprints

| # | Blueprint | Focus Area | Key Artifacts |
| --- | --- | --- | --- |
| **01** | [Monolith to Microservices](./blueprints/01-monolith-to-microservices/README.md) | Zero-downtime incremental modernization | Strangler Fig transition diagram, canary cutover/rollback flow, phased execution playbook, ACL & CDC guardrails. |
| **02** | [Contract-First API Governance](./blueprints/02-contract-first-openapi/README.md) | Multi-team API alignment & breaking-change prevention | CI/CD workflow diagram, CI-validated [`openapi.yaml`](./blueprints/02-contract-first-openapi/openapi.yaml), RFC 7807 error standard, `Idempotency-Key` & `X-Correlation-ID`. |
| **03** | [Three-Layer API Security](./blueprints/03-three-layer-api-security/README.md) | Defense in depth across Edge, App, and Data layers | Layered security diagram, fail-fast sequence diagram, OWASP API Top 10 control matrix, zero-trust invariants. |

---

## Architecture Decision Records (ADRs)

All decisions follow a lightweight MADR structure capturing context, evaluated alternatives, trade-offs, and mitigations.

| ADR | Title | Status |
| --- | --- | --- |
| [ADR-0000](./adrs/0000-adr-template.md) | ADR Template | Reference |
| [ADR-0001](./adrs/0001-strangler-fig-migration.md) | Adopt Strangler Fig Pattern with Anti-Corruption Layer for Legacy Modernization | Accepted |
| [ADR-0002](./adrs/0002-contract-first-openapi.md) | Enforce Contract-First API Governance with OpenAPI 3.0 | Accepted |
| [ADR-0003](./adrs/0003-three-layer-api-security.md) | Standardize Three-Layer Defense-in-Depth API Security | Accepted |

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── validate.yml                      # GitHub Actions: Redocly OpenAPI 3.0 validation
├── adrs/
│   ├── 0000-adr-template.md                  # Reusable MADR template
│   ├── 0001-strangler-fig-migration.md       # Strangler Fig & ACL decision
│   ├── 0002-contract-first-openapi.md        # OpenAPI 3.0 contract-first decision
│   └── 0003-three-layer-api-security.md      # Defense-in-depth security decision
├── blueprints/
│   ├── 01-monolith-to-microservices/
│   │   └── README.md
│   ├── 02-contract-first-openapi/
│   │   ├── README.md
│   │   └── openapi.yaml                      # Executable/linted OpenAPI 3.0.3 contract
│   └── 03-three-layer-api-security/
│       └── README.md
└── README.md
```

---

## Automated Contract Validation

This repository treats architecture specifications as testable artifacts. Every push and pull request runs `.github/workflows/validate.yml` to verify OpenAPI 3.0 compliance via Redocly CLI.

Run the same check locally:

```bash
npx --yes @redocly/cli lint blueprints/02-contract-first-openapi/openapi.yaml
```

## Related Implementation

* **[mcp-governance-starter](https://github.com/andiclone/mcp-governance-starter)** — Companion TypeScript implementation applying Layer 2/3 governance controls (RBAC policy engine, sliding-window rate limiting, recursive PII/secret redaction, and structured NDJSON audit logging) to a Model Context Protocol (MCP) server.