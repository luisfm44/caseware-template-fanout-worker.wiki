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

### Settlement after lease expiry

Lease expiry lets a second JVM replace the claim token and reconcile the existing attempt. A terminal reply can settle after expiry if its claim token and attempt ID still match. A replaced token leaves the reservation with the current claimant. Deferring a lookup requires a live lease.

```mermaid
---
config:
  theme: neutral
  sequence:
    mirrorActors: false
---
sequenceDiagram
    participant A as Worker JVM A
    participant B as Worker JVM B
    participant P as Shared PostgreSQL
    participant H as Controlled HTTP downstream

    A->>P: Claim job 1 and reserve the only slot
    A->>H: Submit the original attempt
    Note over A,P: The lease expires with the reply held
    alt Original token still stored
        H-->>A: Return confirmed APPLIED for the original attempt
        A->>P: Settle with the original token and attempt ID
        P-->>A: Update one row and free the slot
    else B has replaced the token
        B->>P: Reclaim the same reserved attempt
        B->>H: Resolve the original attempt
        H-->>A: Return confirmed APPLIED for the original attempt
        A->>P: Try to settle with the replaced token
        P-->>A: Update zero rows and keep the slot reserved
        Note over A,P: A logs the discarded outcome
        H-->>B: Return confirmed APPLIED for the original attempt
        B->>P: Settle with the new token and original attempt ID
        P-->>B: Update one row and free the slot
    end
    Note over B,H: Job 2 can start, one effect per operation, peak of one
```

The two late-settlement scenarios verify that the waiting job starts, each operation has one effect and the measured peak stays at one. The wider process suite verifies recovery after a forced JVM stop and a turn for a small firm while 30 large-firm jobs are still ready. A separate planner JVM test verifies recovery against the pinned snapshot after the source changes.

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
    accDescr: The template service supplies approved artifact bytes and hashes to the summary service, which verifies and compares them before archiving localized summaries. The firm's updates API selects offers from regional release and engagement data. An offer receipt identifies the offer used for an apply or decline decision. A summary view receipt identifies the archived summary version shown. A planner publishes verification jobs to regional SQS. The Java worker reconciles them through the engagement manager, which owns downstream admission and effects.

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
        FIRM[("Firm database<br/>Index, decisions and summary view receipts")]

        CATALOG --> API
        EVIDENCE -->|"Archived summary and locale"| API
        AUDITOR -->|"Inspect offer or submit decision"| API
        API -->|"Read index and record summary views"| FIRM
        CATALOG --> PLANNER
        PLANNER -->|"Queue flagged work"| QUEUE
        QUEUE -->|"Deliver verification job"| WORKER
        WORKER -->|"Submit or query status"| MANAGER
        API -->|"Apply or decline with offer receipt"| MANAGER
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

The regional proposal delivers verification jobs through SQS with a dead-letter queue. The engagement manager owns global admission and terminal outcome. The worker acknowledges delivery after recording durable completion. A regional rollout requires evidence from the deployed queue, manager and durable archive.

## Reference API verification

The regional reference has **21 HTTP scenarios**. Its offer receipt binds the firm, file, file revision, catalog epoch and offered pair. Apply and decline require that receipt. The simulated manager rejects stale receipts with `409` and replays previously accepted decisions for matching retries. The summary reference has **15 HTTP scenarios**. It verifies approved SHA-256 hashes, computes the net typed changes and checks grouping before promotion. Its view receipt pins the exact localized artifact shown. [Regional receipt guide](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Regional-Version-Selection-Tests) · [Summary reference guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/summary-validation/README.md)

### Connected reference APIs

The **three connected scenarios** start both Spring Boot reference servers on loopback ports. A test driver sends each request using synthetic fixtures. It forwards the offered pair and locale to summary validation.

```mermaid
sequenceDiagram
    participant T as Test driver
    participant R as Regional reference API
    participant S as Summary reference API
    T->>R: GET engagement offer
    alt Eligible offer
        R-->>T: Approved pair and offer receipt
        T->>S: POST offered pair and locale
        alt Approved hashes match
            S-->>T: Verified localized artifact
            T->>S: Record the viewed artifact
            S-->>T: View receipt pinned to the artifact
            T->>R: GET offer after a later release
            R-->>T: Later approved pair
            T->>S: Generate later summary, then read original view receipt
            S-->>T: Original localized artifact
        else Approved bytes changed
            S-->>T: 422 HASH_MISMATCH
        end
    else Withheld offer
        R-->>T: No offered pair
        Note over T,S: Zero summary requests
    end
```

The mock archives and receipts live in memory. The regional proposal separately describes deployed service contracts, durable archives and SQS delivery. [Connected test guide and commands](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/connected-reference-apis/README.md) · [Test evidence](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence) · [Regional system design](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/system-architecture.md) · [Architecture PDF and implementation appendix](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/architecture.pdf) · [Regional acceptance criteria](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md) · [Regional verification](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/regional-verification.md)
