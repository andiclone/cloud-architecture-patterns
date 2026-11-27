# Blueprint 03: Three-Layer API Security (Defense in Depth)

> **Related Decision:** [ADR-0003: Standardize Three-Layer Defense-in-Depth API Security](../../adrs/0003-three-layer-api-security.md)

## Problem Statement

Relying solely on perimeter authentication ("castle-and-moat") leaves internal services exposed to lateral movement, broken object-level authorization (BOLA), mass assignment, and credential leakage in logs.

This blueprint distributes security controls across **three independent layers** so that a bypass in any single control cannot compromise customer data.

---

## Defense-in-Depth Architecture

```mermaid
flowchart TB
    Client["External or Internal Client"] --> L1["Layer 1: Edge and API Gateway<br>TLS 1.3, WAF, Rate Limiting, JWT Verification"]
    L1 -->|Valid Token and Quota| L2["Layer 2: Application Boundary<br>RBAC Scopes, Schema Validation, Idempotency, mTLS"]
    L1 -.->|Reject 401 or 429| Audit["Centralized Security Audit Log<br>Redacted NDJSON and SIEM"]
    L2 -->|Authorized Request| L3["Layer 3: Data and Execution Layer<br>Tenant Isolation, Parameterized Queries, Encryption"]
    L2 -.->|Reject 400 or 403| Audit
    L3 --> Audit
```

---

## Fail-Fast Request Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Layer 1: API Gateway
    participant App as Layer 2: Orders Service
    participant DB as Layer 3: Service DB
    participant Log as Audit Sink

    C->>GW: HTTPS POST /v2/orders with Bearer JWT
    GW->>GW: Verify TLS, WAF, Rate Limit, JWT Signature
    alt Invalid JWT or Quota Exceeded
        GW-->>Log: Emit DENIED or RATE_LIMITED event
        GW-->>C: 401 Unauthorized or 429 Too Many Requests
    else Valid Edge Checks
        GW->>App: Forward over mTLS with verified sub, role, X-Correlation-ID
        App->>App: Validate OpenAPI Schema and RBAC Scope
        alt Schema Error or Unauthorized Role
            App-->>Log: Emit DENIED event with correlationId
            App-->>C: 400 Bad Request or 403 Forbidden
        else Authorized
            App->>DB: Parameterized write with tenant isolation
            DB-->>App: Order persisted
            App-->>Log: Emit ALLOWED event with redacted payload
            App-->>C: 201 Created with X-Correlation-ID
        end
    end
```

---

## Control Matrix by Layer

| Layer | Primary Threats Mitigated (OWASP API Top 10) | Concrete Controls |
| --- | --- | --- |
| **Layer 1: Edge & API Gateway** | Unrestricted Resource Consumption (API4), Broken Authentication (API2), DDoS / Injection probing | TLS 1.3 termination, WAF rules, per-principal sliding-window rate limiting (`429 + Retry-After`), OAuth 2.0 / OIDC JWT signature, issuer, audience, and expiry validation, payload size ceiling. |
| **Layer 2: Application Boundary** | Broken Function/Object-Level Authorization (API1, API5), Mass Assignment (API3) | Service-to-service **mTLS**, fine-grained **RBAC/ABAC** checks on every handler (never trusting client-supplied role fields), strict OpenAPI/Zod schema validation (`additionalProperties: false`), `Idempotency-Key` enforcement. |
| **Layer 3: Data & Audit** | Data Exposure, SQL/NoSQL Injection, Repudiation, Secret Leaks | Least-privilege DB credentials per service, mandatory tenant/owner predicates on queries (Row-Level Security), parameterized queries only, KMS encryption at rest, structured NDJSON audit logs with automated PII/secret redaction. |

---

## Security Invariants

1. **Zero implicit trust inside the cluster:** Backend services must validate caller identity claims propagated by the gateway over mTLS and enforce domain-level authorization locally.
2. **Default-deny policies:** Any unmapped route, unknown scope, or missing policy evaluates to `403 Forbidden`.
3. **No raw secrets in telemetry:** Audit logs, traces, and error payloads (`ProblemDetails`) must pass through a redaction filter before serialization.
4. **Short-lived credentials:** Access tokens expire in `<= 15 minutes`; service certificates rotate automatically via workload identity (SPIFFE/SPIRE or service mesh CA).