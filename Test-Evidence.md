# Test evidence

The `362ef1c` run on `main` passed all **118 tests**. The versioned evidence guide maps each Caseware feedback point to the implementation, scenario and regional acceptance criteria. [Main workflow run](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632) · [Versioned evidence guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/README.md)

| Suite | Verified result | GitHub Actions archive |
| --- | --- | --- |
| Worker | 48 unit and 31 PostgreSQL integration tests. Two-JVM scenarios include crash recovery, late settlement, one effect per operation, a shared limit and a turn for a small firm. | [Test reports and JAR](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632/artifacts/13910411563) |
| Worker quality | SonarQube Quality Gate passed. JaCoCo line and branch coverage and SonarQube overall coverage are 100% for the worker. | [Quality reports](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632/artifacts/13910676292) |
| Regional version selection | 21 HTTP scenarios including stale offer receipts and decision replay. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632/artifacts/13910591752) |
| Summary validation | 15 HTTP scenarios including promotion decisions and retrieval of the original viewed artifact. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632/artifacts/13910501976) |
| Connected reference APIs | Three HTTP scenarios forwarding the offered pair, skipping a withheld offer and rejecting altered approved bytes. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632/artifacts/13910556286) |

For worker tests, open `surefire-reports/` and `failsafe-reports/`. For the HTTP reports, extract the archive and open `evidence/index.html`. When an artifact expires, use the workflow history or reproduce the run locally.

[Getting started](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Getting-Started) · [Verify and scan history](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/ci.yml) · [Regional acceptance criteria](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md)
