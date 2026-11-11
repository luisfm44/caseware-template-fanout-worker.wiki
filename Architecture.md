# Architecture

## Java runtime

Java 25 and Spring Boot 4.1.2 provide the application runtime. With the `demo` profile active, the application plans a sample publication, saves progress in PostgreSQL, and passes persisted operation IDs to two logical workers.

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

- **Planning and resume.** `PublicationFanout` reads bounded, stable pages of eligible engagements. `PostgresFanoutStore` commits a page's jobs and cursor in one transaction. After interruption, the planner resumes from the last committed cursor and keeps the same job IDs.
- **Shared admission.** Two logical workers in the demo share three slots in one JVM. Each admitted operation holds its permit until the downstream confirms a terminal outcome. A caller timeout can end the caller's wait while the operation still occupies its slot.
- **Recovery.** `OperationId` identifies the firm, engagement, publication and engagement revision. Retries reuse it. After a lost reply, the client looks up authoritative status before deciding whether to submit again. A confirmed applied result completes the job with a single downstream effect.

### Recovering a lost reply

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

[Versioned worker diagrams and component responsibilities](https://github.com/luisfm44/caseware-template-fanout-worker/blob/1865395888d7f92b9f1ce391c01d563b4fd95033/docs/worker-architecture.md) · [Design decisions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/1865395888d7f92b9f1ce391c01d563b4fd95033/docs/worker-design.md) · [Run the demo](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Getting-Started)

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

Background verification uses an exception planner and a regional SQS queue. A worker leases the job and calls the engagement manager using a stable operation ID. The manager controls shared admission and supplies authoritative status. The worker acknowledges the queue item after durable completion. A production rollout requires a durable job consumer, a real downstream adapter and admission coordination across worker processes.

[Versioned regional system architecture](https://github.com/luisfm44/caseware-template-fanout-worker/blob/1865395888d7f92b9f1ce391c01d563b4fd95033/docs/system-architecture.md) · [System proposal and implementation appendix](https://github.com/luisfm44/caseware-template-fanout-worker/blob/1865395888d7f92b9f1ce391c01d563b4fd95033/docs/architecture.pdf) · [AWS cost model](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/aws-cost-model.xlsx)
