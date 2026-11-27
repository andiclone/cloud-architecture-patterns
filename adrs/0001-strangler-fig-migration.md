# ADR-0001: Adopt Strangler Fig Pattern with Anti-Corruption Layer for Legacy Modernization

- **Status:** Accepted
- **Date:** 2026-11-27
- **Context Owner:** Application Architecture

## Context

An enterprise web platform built as a single deployable monolith suffers from tightly coupled modules, 3-week release cycles, and high blast radius whenever core workflows change. The business requires continuous feature delivery and strict uptime guarantees (`99.9%` availability), ruling out extended maintenance windows or multi-quarter feature freezes.

## Decision

We will modernize the platform incrementally using the **Strangler Fig** pattern:

1. Introduce an API Gateway / routing proxy as the single entry point to intercept and route requests by domain path and canary weight.
2. Extract one bounded context at a time into an independently deployable microservice with a dedicated datastore.
3. Isolate new services from legacy schemas and conventions using an **Anti-Corruption Layer (ACL)**.
4. Synchronize state temporarily via **Change Data Capture (CDC) / Outbox events** during transition, shifting source-of-truth ownership only after shadow parity and canary SLOs pass.

## Alternatives Considered

| Option | Pros | Cons | Why Rejected / Chosen |
| --- | --- | --- | --- |
| **Big-Bang Rewrite** | Clean greenfield architecture; no transitional sync code. | High failure risk; 12–18 months without value delivery; massive cutover risk and lost edge-case parity. | **Rejected** — violates business continuity and incremental value requirements. |
| **Strangler Fig + ACL (Chosen)** | Zero-downtime incremental rollout; fast rollback per route; delivers business value per extracted domain. | Temporary complexity from dual-running systems, CDC sync, and ACL maintenance. | **Chosen** — balances delivery speed, risk control, and clean long-term boundaries. |
| **In-Place Modular Monolith Only** | Lower operational overhead; no distributed transactions or network hops. | Does not solve independent scaling, runtime stack modernization, or polyglot team autonomy. | **Rejected** — kept as a preliminary cleanup step only where full service extraction is unnecessary. |

## Consequences

### Positive
- Production value is delivered domain by domain instead of waiting for a full platform rewrite.
- Gateway-level weighted routing enables safe canary releases and sub-2-minute rollbacks.
- The ACL prevents legacy database coupling from leaking into newly designed services.

### Trade-offs & Risks
- **Transitional overhead:** Teams temporarily operate both systems and monitor data synchronization pipelines.
- **Eventual consistency:** Async CDC/outbox replication introduces brief replication lag between legacy and new datastores.
- **Incomplete migrations:** Without strict decommissioning milestones, organizations risk ending up with a "distributed monolith" plus an abandoned legacy core.

### Mitigations
- Define explicit **Phase 4 decommissioning criteria** in every migration epic so sync pipelines and legacy routes are deleted after cutover.
- Require automated **shadow parity checks** and **idempotency keys** before routing live write traffic.
- Enforce a strict rule prohibiting new microservices from opening direct connections to the legacy database.