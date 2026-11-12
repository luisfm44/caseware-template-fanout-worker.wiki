# Architecture

## Durable PostgreSQL worker

Planning pins an eligibility snapshot. PostgreSQL commits each page's jobs, snapshot ID and cursor together. Each independent worker JVM leases ready jobs, participates in firm rotation and shares the same capacity pool. An unresolved attempt holds its reservation until the downstream reports a terminal status. Each JVM alternates its preferred claim between due reconciliation and new admission after a successful claim. When the preferred kind is unavailable it tries the other. PostgreSQL still checks shared capacity and advances the firm cursor when a new admission succeeds.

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

Lease expiry lets a second JVM replace the claim token and reconcile the existing attempt. A terminal reply can settle after expiry if its claim token and attempt ID still match. A replaced token leaves the reservation with the current claimant. A late deferral also requires the current token and attempt, even after lease expiry. Pending responses use the greater of Retry-After and poll backoff. The HTTP deadline covers headers and body, and a reclaimed lookup receives the deadline plus the configured claim margin.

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

The process suite also holds a slow confirmation across several nominal leases and cuts both PostgreSQL connections after the remote effect. The workers resume from persisted state and retain the original attempt. The [manual two-JVM demo](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/README.md#run-two-durable-workers-locally) uses the real planner and a loopback mock to seed and complete 12 jobs.

### Mixed admission and reconciliation test sequence

The test holds both JVMs in status lookups while four large-firm attempts reserve slots in a pool of five. After adding the small firm's job, the fixture releases one pending reply. Two other reconciliations are still due. The next downstream request submits the small firm's job.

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

    Note over P,H: Four large-firm attempts are SUBMITTED. The fifth slot is free.
    par Worker A reconciles
        A->>P: Claim a due large-firm attempt
        A->>H: Resolve the original attempt
    and Worker B reconciles
        B->>P: Claim another due large-firm attempt
        B->>H: Resolve the original attempt
    end
    Note over P: Small-firm job becomes READY
    H-->>A: Return PENDING after a delay
    A->>P: Defer the lookup and keep its reservation
    A->>P: Try fresh admission before the next reconciliation
    P-->>A: Reserve the free slot for the small firm
    A->>H: Submit the small-firm attempt
    H-->>A: Return APPLIED after one effect
    A->>P: Settle the small-firm attempt and release its slot
    Note over P,H: Four original reservations are still active. The measured peak is five.
```

[Mixed-workload regression and test assertions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/README.md#reproduce-the-postgresql-tests)

The one-JVM demo uses two logical workers and an in-memory downstream simulator. It reports seven effects, zero duplicates, a peak of three and one reconciliation.

[Worker architecture and process assertions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/worker-architecture.md) · [Worker design](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/worker-design.md) · [Test evidence](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence)

## Proposed regional system

The regional proposal uses SQS delivery and a PostgreSQL execution ledger. The test evidence for the current repository uses PostgreSQL polling and local HTTP fixtures.

```mermaid
---
config:
  theme: neutral
  htmlLabels: false
  flowchart:
    rankSpacing: 29
    nodeSpacing: 23
    wrappingWidth: 186
    subGraphTitleMargin:
      top: 4
      bottom: 20
---
flowchart TB
    accTitle: Proposed regional offer and summary flow
    accDescr: The regional updates API serves verified offers. When a summary is missing it enqueues the exact comparison, and the summary service replicates the verified artifact. The engagement manager orders decision admission with withdrawal through the template authority. Unknown or flagged baselines can enter the separate background verification flow.

    subgraph SHARED["Shared template services"]
        RELEASE["Template service and authority<br/>Release, outbox and decision grants"]
        SUMMARY["Summary service<br/>Verify hashes and compare versions"]
        ARCHIVE[("Versioned summary archive")]
        RELEASE -->|"Approved artifacts"| SUMMARY
        SUMMARY -->|"Promote validated summary"| ARCHIVE
    end

    subgraph REGION["Firm home region"]
        CATALOG["Regional catalog"]
        EVIDENCE[("Regional evidence store")]
        API["Regional updates API<br/>Select offer and summary pair"]
        AUDITOR["Auditor"]
        SUMMARY_JOBS["Summary generation queue"]
        FIRM[("Firm database<br/>Index, decisions and receipts")]
        MANAGER["Engagement manager<br/>Shared admission and effects"]

        CATALOG -->|"Read active release"| API
        EVIDENCE -->|"Read archived summary"| API
        AUDITOR -->|"Inspect offer or submit decision"| API
        API -->|"Record the viewed artifact"| FIRM
        API -->|"On miss, enqueue exact comparison"| SUMMARY_JOBS
        API -->|"Apply or decline with offer receipt"| MANAGER
        MANAGER -->|"Commit verified metadata or decision"| FIRM
    end

    RELEASE -->|"Relay release revision"| CATALOG
    MANAGER -->|"Order decision admission with withdrawal"| RELEASE
    SUMMARY_JOBS -->|"Generate exact pair, locale and policy"| SUMMARY
    ARCHIVE -->|"Replicate promoted versions"| EVIDENCE

    classDef shared fill:#f6f8fa,stroke:#8c959f,color:#24292f
    classDef regional fill:#e6ffec,stroke:#2da44e,color:#24292f
    class RELEASE,SUMMARY,ARCHIVE shared
    class CATALOG,EVIDENCE,API,AUDITOR,SUMMARY_JOBS,MANAGER,FIRM regional
```

The regional API queues the exact comparison on a summary miss and shows **Preparing summary**. The engagement manager asks the template authority to order new decision admission with withdrawal.

### Background delivery and reconciliation

```mermaid
---
config:
  theme: neutral
  htmlLabels: false
  flowchart:
    rankSpacing: 24
    nodeSpacing: 32
    wrappingWidth: 183
---
flowchart TB
    accTitle: Proposed regional background verification and recovery
    accDescr: The planner atomically commits the page checkpoint and its jobs in a PostgreSQL outbox. A relay publishes committed jobs to SQS Standard. The worker uses a PostgreSQL ledger to record claims and attempt outcomes. The ledger reconciler can query the engagement manager independently of SQS. Repeated unacknowledged deliveries can enter a dead-letter queue and be redriven without replacing the operation ID or its durable history and budget.

    PLANNER["Exception planner"]
    OUTBOX[("PostgreSQL page checkpoint and outbox")]
    RELAY["Outbox relay"]
    QUEUE["SQS Standard"]
    DLQ["Dead-letter queue"]
    WORKER["Java fan-out worker"]
    LEDGER[("PostgreSQL execution ledger")]
    RECOVERY["Ledger reconciler"]
    MANAGER["Engagement manager<br/>Shared admission and effects"]

    PLANNER -->|"Commit page and jobs atomically"| OUTBOX
    OUTBOX -->|"Read committed jobs"| RELAY
    RELAY -->|"Publish OperationId"| QUEUE
    QUEUE -->|"Deliver verification job"| WORKER
    QUEUE -.->|"Receive limit"| DLQ
    DLQ -.->|"Redrive"| QUEUE
    WORKER <-->|"Claim and settle attempts"| LEDGER
    WORKER -->|"Submit or query status"| MANAGER
    RECOVERY <-->|"Scan and settle unresolved attempts"| LEDGER
    RECOVERY -->|"Query the same attempt"| MANAGER

    classDef background fill:#ddf4ff,stroke:#218bff,color:#24292f
    classDef regional fill:#e6ffec,stroke:#2da44e,color:#24292f
    class PLANNER,OUTBOX,RELAY,QUEUE,DLQ,WORKER,LEDGER,RECOVERY background
    class MANAGER regional
```

The outbox relay publishes committed planner pages. The reconciler can look up and settle a recorded attempt after its SQS delivery expires or moves to the DLQ.

The worker commits terminal outcomes before acknowledging deliveries. SQS sends repeatedly unacknowledged deliveries to the DLQ under its receive limit. Redrive returns a delivery with the original operation ID and preserves the ledger's result, attempt history and remaining budget. Regional rollout requires evidence from the deployed queue, manager and durable archive. [Regional delivery and redrive rules](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/system-architecture.md#dead-letter-delivery-and-redrive) · [Regional readiness tests](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/regional-verification.md)

## Reference API verification

The regional reference has **21 HTTP scenarios**. Its offer receipt binds the firm, file, file revision, catalog epoch and offered pair. Apply and decline require that receipt. The simulated manager rejects stale receipts with `409` and replays previously accepted decisions for matching retries. The summary reference has **16 HTTP scenarios**. It verifies approved SHA-256 hashes, computes the net typed changes and checks grouping before promotion. Its view receipt pins the exact localized artifact shown. A fresh mock returns 404 for an earlier instance’s receipt and summary identifiers. [Regional receipt guide](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Regional-Version-Selection-Tests) · [Summary reference guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/summary-validation/README.md)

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
