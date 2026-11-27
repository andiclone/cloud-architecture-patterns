# Blueprint 01: Incremental Monolith-to-Microservices Migration (Strangler Fig)

> **Related Decision:** [ADR-0001: Adopt Strangler Fig Pattern with Anti-Corruption Layer](../../adrs/0001-strangler-fig-migration.md)

## Problem Statement

Legacy enterprise monoliths accumulate tightly coupled business domains, shared relational schemas, and slow release trains. Rewriting the entire platform from scratch ("Big-Bang") introduces unacceptable delivery risk, freezes feature velocity, and often fails to reach parity with years of undocumented edge cases.

This blueprint defines a **zero-downtime, reversible migration strategy** that extracts one bounded context at a time behind an edge routing layer while preserving business continuity.

---

## Transition Architecture

During migration, both the legacy monolith and the newly extracted microservice coexist behind an API Gateway. An **Anti-Corruption Layer (ACL)** isolates the new service from legacy data models, while **Change Data Capture (CDC)** or an **Outbox** keeps data synchronized until the legacy tables are retired.

```mermaid
flowchart TB
    Client["Web, Mobile, and Partner Clients"] --> GW["API Gateway / Routing Proxy<br>Path and Weighted Canary Routing"]

    GW -->|Unmigrated routes: /api/v1/billing| Mono["Legacy Monolith"]
    GW -->|Migrated route: /api/v2/orders<br>Canary 10% to 50% to 100%| MS["New Orders Microservice"]

    MS --> ACL["Anti-Corruption Layer<br>Schema and Protocol Translation"]
    ACL -->|Fallback reads and legacy lookups| Mono

    Mono --> LegacyDB[("Legacy Shared Database")]
    MS --> NewDB[("Dedicated Service Database")]

    LegacyDB -.->|CDC / Event Sync<br>Transition Phase Only| Bus["Event Bus / Queue"]
    Bus -.->|Async Projection| NewDB
```

---

## Cutover & Rollback Flow

Before shifting production traffic, the new service validates behavioral parity through shadow traffic and progressive canary weights. Any SLO breach triggers an automated route rollback at the gateway level without redeploying code.

```mermaid
flowchart LR
    Start["1. Shadow Mode<br>Mirror read traffic"] --> Parity{"Parity >= 99.9%<br>and latency within SLO?"}
    Parity -->|No| Fix["Investigate diffs<br>Patch ACL or Service"]
    Fix --> Start
    Parity -->|Yes| Canary["2. Canary Cutover<br>Route 5% to 25% to 50%"]
    Canary --> Health{"Error rate and p95<br>healthy for 24h?"}
    Health -->|No| Rollback["Instant Gateway Rollback<br>Shift 100% back to Monolith"]
    Rollback --> Fix
    Health -->|Yes| Full["3. Full Cutover 100%<br>New DB becomes Source of Truth"]
    Full --> Decom["4. Decommission<br>Stop sync and retire legacy code"]
```

---

## Phased Execution Playbook

| Phase | Objective | Key Activities | Exit Criteria |
| --- | --- | --- | --- |
| **0. Domain Selection** | Pick the right first slice | Map domain seams; choose a high-change, medium-risk bounded context with clear read/write boundaries. | Bounded context contract and data ownership matrix signed off. |
| **1. Edge Abstraction** | Decouple clients from backend topology | Place an API Gateway / reverse proxy in front of the monolith; propagate `X-Correlation-ID` across hops. | 100% of target domain traffic passes through the gateway with baseline latency metrics. |
| **2. Dual-Run & ACL** | Build the service without leaking legacy coupling | Stand up the microservice with its own datastore; add an ACL to translate legacy IDs/DTOs; backfill and enable CDC sync. | Shadow traffic shows response parity within defined tolerance and zero data drift. |
| **3. Progressive Cutover** | Shift live traffic safely | Enable weighted canary routing (`5% -> 25% -> 50% -> 100%`); enforce idempotency keys on write endpoints. | Stable 100% traffic on the new service for 1 full business cycle without Sev-1/Sev-2 incidents. |
| **4. Decommission** | Eliminate operational debt | Flip source of truth to the new DB, disable sync pipelines, archive legacy tables, and delete dead code in the monolith. | Legacy module removed from build pipeline; zero runtime calls to old endpoints. |

---

## Non-Functional Guardrails

* **Data Ownership:** The new microservice must never query the legacy database directly; all legacy interactions go through the ACL or versioned internal APIs.
* **Idempotency:** Write operations during dual-run/sync phases must accept an `Idempotency-Key` header to prevent duplicate records during retries.
* **Observability:** Distributed tracing (`traceparent` / `correlationId`) must span Gateway, Monolith, ACL, and Microservice so parity diffs are debuggable in minutes.
* **Reversibility:** Every cutover step up to Phase 3 must remain reversible within `< 2 minutes` via gateway configuration alone.