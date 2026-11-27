# ADR-0003: Standardize Three-Layer Defense-in-Depth API Security

- **Status:** Accepted
- **Date:** 2026-11-27
- **Context Owner:** Application Architecture

## Context

As services are extracted from the monolith into distributed cloud workloads, east-west network traffic increases and API endpoints are consumed by web apps, B2B partners, and AI agents. Relying solely on perimeter API Gateway authentication leaves services vulnerable to misconfigured routes, lateral movement, and Broken Object-Level Authorization (BOLA).

## Decision

All externally and internally exposed APIs must implement a **three-layer security model**:

1. **Layer 1 (Edge & API Gateway):** Enforce TLS 1.3, WAF filtering, sliding-window rate limiting, payload caps, and OAuth 2.0 / OIDC JWT verification before traffic enters the cluster.
2. **Layer 2 (Application Boundary):** Require mTLS for service-to-service calls, strict OpenAPI/schema validation, and explicit RBAC/object-level authorization inside each microservice.
3. **Layer 3 (Data & Audit):** Enforce per-service least-privilege database roles, tenant-scoped parameterized queries, encryption at rest, and redacted structured audit logging linked by `X-Correlation-ID`.

## Alternatives Considered

| Option | Pros | Cons | Why Rejected / Chosen |
| --- | --- | --- | --- |
| **Perimeter-Only Gateway Auth** | Minimal boilerplate inside microservices. | Single point of failure; no protection against internal lateral movement or object-level authorization bugs (BOLA). | **Rejected** — fails zero-trust and OWASP API security standards. |
| **Three-Layer Defense in Depth (Chosen)** | Clear separation of coarse edge controls vs. fine-grained domain authorization; resilient against single-control bypass. | Slight latency overhead (`mTLS` + local policy checks) and shared middleware maintenance. | **Chosen** — provides enterprise-grade security across human, partner, and AI-agent clients. |
| **Full Sidecar Policy Offload Only** | Centralizes all rules outside application code. | Domain-specific object ownership checks still require application context and database lookups. | **Rejected as sole layer** — sidecars complement Layer 2 transport (`mTLS`) but do not replace domain authorization. |

## Consequences

### Positive
- Malicious, unauthenticated, and abusive traffic is rejected early at the edge (`fail-fast`), protecting compute and database capacity.
- Domain services enforce object-level ownership locally, mitigating OWASP API1 (BOLA) and API5 (BFLA).
- Correlated, redacted audit trails support incident response and compliance without leaking PII or credentials.

### Trade-offs & Risks
- **Operational complexity:** Managing mTLS certificates, JWKS key rotation, and consistent logging across services requires platform automation.
- **Latency budget:** Adding gateway validation, mTLS handshakes, and structured redaction introduces a few milliseconds per hop.

### Mitigations
- Provide shared platform middleware / starter templates (e.g., standardized gateway wrappers and redactors) so teams do not re-implement security primitives manually.
- Automate certificate issuance and rotation via the container platform / service mesh.
- Cache JWKS public keys at the gateway with bounded TTLs to keep edge verification latency minimal.