# Architecture

## Durable PostgreSQL worker

Planning pins an eligibility snapshot. PostgreSQL commits each page's jobs, snapshot ID and cursor together. Each independent worker JVM leases ready jobs, participates in firm rotation and shares the same capacity pool. An unresolved attempt holds its reservation until the downstream reports a terminal status.

```mermaid
---
config:
  theme: neutral
  htmlLabels: false
  flowchart:
    rankSpacing: 28
    nodeSpacing: 20
    wrappingWidth: 220
    subGraphTitleMargin:
      top: 4
      bottom: 18
---
flowchart TB
    accTitle: Durable PostgreSQL worker
    accDescr: PublicationFanout commits planned jobs and a pinned snapshot checkpoint to a shared PostgreSQL schema. Two independent JVMs claim work through the same capacity pool and firm cursor. Each uses the HTTP adapter to submit or resolve an attempt using the same operation and attempt IDs.

    PLANNER["PublicationFanout<br/>Read a bounded page from a pinned snapshot"]
    DB[("Shared PostgreSQL schema<br/>Jobs, checkpoints, leases, capacity and firm cursor")]

    subgraph WORKERS["Independent JVMs · postgres-worker"]
        direction LR
        FIRST["Worker JVM A<br/>DurableWorker and HTTP adapter"]
        SECOND["Worker JVM B<br/>DurableWorker and HTTP adapter"]
        FIRST ~~~ SECOND
    end

    DOWNSTREAM["Downstream HTTP contract<br/>OperationId and attemptId"]

    PLANNER -->|"Commit jobs and checkpoint together"| DB
    DB <-->|"Claim, defer or settle"| WORKERS
    WORKERS <-->|"Submit or resolve"| DOWNSTREAM

    classDef dependency fill:#f6f8fa,stroke:#8c959f,color:#24292f
    classDef planning fill:#e6ffec,stroke:#2da44e,color:#24292f
    classDef execution fill:#ddf4ff,stroke:#218bff,color:#24292f
    class DOWNSTREAM dependency
    class PLANNER,DB planning
    class FIRST,SECOND execution
```

The process tests verify recovery after a forced JVM stop, one applied effect per operation, a shared limit and a turn for a small firm while 30 large-firm jobs are still ready. A separate planner JVM test verifies recovery against the pinned snapshot after the source changes.

The one-JVM demo uses two logical workers and an in-memory downstream simulator. It reports seven effects, zero duplicates, a peak of three and one reconciliation.

[Worker architecture and process assertions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/worker-architecture.md) · [Worker design](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/worker-design.md) · [Test evidence](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence)

## Proposed regional system

```mermaid
---
config:
  theme: neutral
  htmlLabels: false
  flowchart:
    rankSpacing: 26
    nodeSpacing: 20
    wrappingWidth: 205
    subGraphTitleMargin:
      top: 4
      bottom: 20
---
flowchart TB
    accTitle: Proposed regional system architecture
    accDescr: The template service supplies approved artifact bytes and hashes to the summary service, which verifies and compares them before archiving localized summaries. The firm's updates API selects offers from regional release and engagement data and serves archived summaries with view receipts. A planner publishes verification jobs to regional SQS. The Java worker reconciles them through the engagement manager, which owns downstream admission and effects.

    subgraph SHARED["Shared template services"]
        direction LR
        RELEASE["Template service<br/>Release and outbox"]
        SUMMARY["Summary service<br/>Verify hashes and compare versions"]
        ARCHIVE[("Versioned summary archive<br/>Verified facts and localized text")]
        RELEASE -->|"Approved artifact bytes and hashes"| SUMMARY
        SUMMARY -->|"Promote validated summary"| ARCHIVE
    end

    subgraph REGION["Firm home region"]
        direction TB
        CATALOG["Regional catalog"]
        EVIDENCE[("Regional evidence store")]
        API["Regional updates API<br/>Select offer and summary pair"]
        AUDITOR["Auditor"]
        PLANNER["Exception planner"]
        QUEUE["Regional SQS"]
        WORKER["Java fan-out worker"]
        MANAGER["Engagement manager<br/>Shared admission and effects"]
        FIRM[("Firm database<br/>Index, decisions and view receipts")]

        CATALOG --> API
        EVIDENCE -->|"Archived summary and locale"| API
        AUDITOR -->|"List, inspect, decide"| API
        API -->|"Read index and save receipts"| FIRM
        CATALOG --> PLANNER
        PLANNER -->|"Queue flagged work"| QUEUE
        QUEUE -->|"Deliver verification job"| WORKER
        WORKER -->|"Submit or query status"| MANAGER
        API -->|"Submit a decision"| MANAGER
        MANAGER -->|"Commit verified metadata"| FIRM
    end

    RELEASE -->|"Relay release revision"| CATALOG
    ARCHIVE -->|"Replicate promoted versions"| EVIDENCE

    classDef shared fill:#f6f8fa,stroke:#8c959f,color:#24292f
    classDef regional fill:#e6ffec,stroke:#2da44e,color:#24292f
    classDef background fill:#ddf4ff,stroke:#218bff,color:#24292f
    class RELEASE,SUMMARY,ARCHIVE shared
    class CATALOG,EVIDENCE,API,AUDITOR,MANAGER,FIRM regional
    class PLANNER,QUEUE,WORKER background
```

The regional proposal delivers verification jobs through SQS with a dead-letter queue. The engagement manager owns global admission and terminal outcome. The worker acknowledges delivery after recording durable completion. Regional queue delivery, production manager integration and owner-side acceptance are pending.

## Reference API verification

The version-selection API has 13 HTTP scenarios. The summary API has 15. The summary verifies approved SHA-256 hashes, computes the net typed changes and checks grouping before promotion. Invalid or unavailable grouping uses complete verified rules or preserves the existing verified artifact. Unsupported edits require editorial review. The original French receipt still resolves to v7 after v8 is promoted.

[Regional system design](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/system-architecture.md) · [Architecture PDF and implementation appendix](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/architecture.pdf) · [Owner acceptance](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md) · [Regional verification](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/regional-verification.md)
