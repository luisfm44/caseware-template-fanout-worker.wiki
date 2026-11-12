# Architecture

## Java runtime

Java 25 and Spring Boot 4.1.2 provide the application runtime. Use the `postgres-worker` profile to consume jobs from a shared PostgreSQL store. The `demo` profile runs a sample publication in one JVM with two logical workers and a simulated downstream.

### Local demo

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
    accTitle: Java worker demo
    accDescr: Spring Boot launches DemoRunner. PublicationFanout commits jobs and a checkpoint in PostgreSQL. DemoRunner reads the stored IDs and supplies them to two workers with three shared permits. The retry client submits or reconciles each ID through a simulator. DemoRunner writes the final report.

    RUNNER["DemoRunner<br/>Java 25 · Spring Boot 4.1.2"]
    REPORT["fanout-demo.json"]

    subgraph PLAN["Plan and resume"]
        direction LR
        PLANNER["PublicationFanout<br/>Seven jobs across four pages"]
        DB[("PostgreSQL<br/>Jobs and checkpoint")]
        PLANNER -->|"Commit each page"| DB
    end

    subgraph EXEC["Execute persisted jobs"]
        direction TB
        WORKERS["FanoutWorker A and B"]
        ADMIT["Shared admission<br/>Three permits in one JVM"]
        CLIENT["RetryingDownstreamClient"]
        TRANSPORT["SimulatedDownstream<br/>Effects tracked by ID"]
        WORKERS -->|"Reserve and release"| ADMIT
        WORKERS -->|"Dispatch"| CLIENT
        CLIENT -->|"Submit or reconcile"| TRANSPORT
    end

    RUNNER --> PLAN
    PLAN -->|"DemoRunner reads stored OperationIds"| EXEC
    EXEC -->|"DemoRunner writes results"| REPORT

    classDef app fill:#f6f8fa,stroke:#8c959f,color:#24292f
    classDef planning fill:#e6ffec,stroke:#2da44e,color:#24292f
    classDef execution fill:#ddf4ff,stroke:#218bff,color:#24292f
    class RUNNER,REPORT app
    class PLANNER,DB planning
    class WORKERS,ADMIT,CLIENT,TRANSPORT execution
```

- **Planning and resume.** `PublicationFanout` pins the eligibility source's snapshot and reads bounded pages. `PostgresFanoutStore` commits each page's jobs, snapshot ID and next cursor in one transaction. After a restart, the planner resumes from the stored snapshot and cursor. Planning stops if that snapshot is unavailable or the source returns a different one.
- **Shared admission.** Two logical workers in the demo share three slots in one JVM. Each admitted operation holds its permit until the downstream confirms a terminal outcome. A caller timeout can end the caller's wait while the operation still occupies its slot.
- **Recovery.** `OperationId` identifies the firm, engagement, publication and engagement revision. Retries reuse it. After a lost reply, the client looks up authoritative status before deciding whether to submit again. A confirmed applied result completes the job with a single downstream effect.

### Recovering a lost reply in the demo

```mermaid
---
config:
  theme: neutral
  sequence:
    mirrorActors: false
---
sequenceDiagram
    participant D as DemoRunner
    participant W as FanoutWorker
    participant A as Shared admission
    participant C as RetryingDownstreamClient
    participant T as SimulatedDownstream

    D->>W: tryStart(OperationId)
    W->>A: Reserve one permit
    A-->>W: Permit
    W->>C: Start with OperationId
    C->>T: Submit OperationId
    W-->>D: Caller future
    D->>T: Complete the pending batch
    Note over T: Record effect by ID
    T-->>C: Reply lost after effect
    C->>T: Reconcile the same OperationId
    T-->>C: APPLIED
    C-->>W: Confirmed terminal success
    W->>A: Close the permit
    W-->>D: Complete the caller future
```

[Versioned worker diagrams and component responsibilities](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/worker-architecture.md) · [Design decisions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/worker-design.md) · [Run the demo](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Getting-Started)

### Durable PostgreSQL worker

- **Claim and capacity.** Each `postgres-worker` JVM polls PostgreSQL. The claim transaction reserves shared capacity and leases a pending job. All JVMs in the same PostgreSQL schema share one capacity pool. An attempt with an unresolved outcome continues to occupy a slot.
- **Scheduling by firm.** The claim transaction rotates among firms with pending jobs. A small firm can receive the next available turn while a larger firm still has work queued.
- **Recovery.** Another JVM can take over an expired lease and reconcile the original operation ID. The two-JVM integration suite uses a controlled HTTP downstream to check recovery after process loss, one applied effect per operation and the global capacity limit. The same suite checks that a small firm gets a turn under a large firm's backlog.

### Package responsibilities

`planning` handles publication paging and checkpoints. `execution` owns job processing, admission and retry contracts. `adapter.postgres`, `adapter.http` and `adapter.memory` supply implementations at those boundaries. `bootstrap` wires the runtime and `demo` contains the local scenario.

[Durable worker and two-JVM tests](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/README.md#durable-worker-and-process-recovery) · [Regional integration contracts](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/regional-verification.md)

## Proposed regional system

The general design publishes shared template versions through a transactional outbox. Regional consumers update a local catalog. The regional API combines that catalog with the firm's engagement index so it can offer updates using verified metadata. Firm data, receipts, queues, logs and backups stay in their home region.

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
    accDescr: Shared template services publish release revisions to a regional catalog and replicate approved summaries to a regional evidence store. The regional updates API serves the auditor using authorized firm data. A regional exception planner enqueues SQS verification jobs for the Java worker, which submits and reconciles work through the engagement manager.

    subgraph SHARED["Shared template services"]
        direction LR
        RELEASE["Template service<br/>Release and outbox"]
        SUMMARY["Summary service<br/>Compare and archive"]
    end

    subgraph REGION["Firm home region"]
        direction TB
        CATALOG["Regional catalog"]
        EVIDENCE[("Regional evidence store")]
        API["Regional updates API"]
        AUDITOR["Auditor"]
        PLANNER["Exception planner"]
        QUEUE["Regional SQS"]
        WORKER["Java fan-out worker"]
        MANAGER["Engagement manager"]
        FIRM[("Firm database<br/>Index and receipts")]

        CATALOG --> API
        EVIDENCE --> API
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
    SUMMARY -->|"Replicate archive"| EVIDENCE

    classDef shared fill:#f6f8fa,stroke:#8c959f,color:#24292f
    classDef regional fill:#e6ffec,stroke:#2da44e,color:#24292f
    classDef background fill:#ddf4ff,stroke:#218bff,color:#24292f
    class RELEASE,SUMMARY shared
    class CATALOG,EVIDENCE,API,AUDITOR,MANAGER,FIRM regional
    class PLANNER,QUEUE,WORKER background
```

The proposed deployment sends verification jobs from a regional exception planner to an Amazon SQS Standard queue with a regional dead-letter queue. The regional worker uses a durable ledger and calls the engagement manager with a stable operation ID. The manager owns admission and authoritative operation status. The worker acknowledges the delivery after recording a terminal result. The proposal uses the firm identifier for SQS Fair Queues to reduce dwell time for quieter firms. The local PostgreSQL rotation gives ready firms explicit turns. The SQS consumer, regional deployment and integration with the owning engagement manager still need implementation and acceptance.

### Summary service acceptance

The regional updates API selects the exact version pair. The owning summary service validates the approved artifact hashes and net changes, checks any proposed grouping, renders the summary and preserves the approved version for audit. Owner-side CI evidence is pending. [Summary acceptance fixtures](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md#summary-service) · [Issue #27](https://github.com/luisfm44/caseware-template-fanout-worker/issues/27)

[Versioned regional system architecture](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/system-architecture.md) · [System proposal and implementation appendix](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/architecture.pdf) · [AWS cost model](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/aws-cost-model.xlsx)

Track the README and architecture documentation refresh in [Issue #30](https://github.com/luisfm44/caseware-template-fanout-worker/issues/30).
