# Test evidence

The `b36f05a` run on `main` passed all **129 tests** and six CI checks. The versioned guide maps the Caseware feedback to implementation, test scenarios and regional acceptance criteria. [Main workflow run](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43150339789) · [Versioned evidence guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/README.md)

| Suite | Verified result | GitHub Actions archive |
| --- | --- | --- |
| Worker | 54 unit and 35 PostgreSQL integration tests. The two-JVM scenarios cover crash recovery, slow replies, a connection outage after the downstream effect, shared capacity and a turn for a small firm. | [Test reports and JAR](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43150339789/artifacts/13913911001) |
| Worker quality | SonarQube Quality Gate passed. JaCoCo line and branch coverage and SonarQube overall coverage are 100% for the worker. | [Coverage and Quality Gate](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43150339789/artifacts/13914270728) |
| Regional version selection | 21 HTTP scenarios including stale offer receipts and decision replay. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43150339789/artifacts/13914415029) |
| Summary validation | 16 HTTP scenarios including promotion, receipt replay and HTTP 404 for identifiers from a previous mock instance. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43150339789/artifacts/13913078030) |
| Connected reference APIs | Three HTTP scenarios forwarding the offered pair, skipping a withheld offer and rejecting altered approved bytes. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43150339789/artifacts/13913142970) |

The mixed-workload regression verifies that a small firm can complete once with a free slot while two JVMs reconcile the large firm's unresolved attempts. It checks the original reservations and the global capacity limit. [Regression setup and assertions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/README.md#reproduce-the-postgresql-tests) · [Latest main CI runs](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)

For worker tests, open `surefire-reports/` and `failsafe-reports/`. For HTTP reports, extract the archive and open `evidence/index.html`. When an artifact expires, use the workflow history or reproduce the run locally.

[Manual two-JVM demo](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/README.md#run-two-durable-workers-locally) · [Getting started](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Getting-Started) · [Verify and scan history](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/ci.yml) · [Regional acceptance criteria](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md)
