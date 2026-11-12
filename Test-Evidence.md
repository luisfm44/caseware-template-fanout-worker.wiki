# Test evidence

These results come from commit `b80c148` on `main`. The [versioned evidence guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/README.md) maps each Caseware feedback point to the implementation, test scenario, local command and pending regional acceptance.

| Suite | Verified result | GitHub Actions archive |
| --- | --- | --- |
| Worker | 48 unit and 29 PostgreSQL integration tests. The process suite covers crash recovery, one effect, a shared limit and a turn for a small firm. | [Test reports and JAR](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43134129499/artifacts/13905974454) |
| Worker quality | SonarQube Quality Gate passed. JaCoCo line and branch coverage and SonarQube overall coverage are 100%. | [Quality reports](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43134129499/artifacts/13906113674) |
| Regional version selection | 13 HTTP scenarios. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43134129446/artifacts/13906906514) |
| Summary validation | 15 HTTP scenarios. | [HTML and Surefire results](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43134129467/artifacts/13907106040) |

For worker tests, open `surefire-reports/` and `failsafe-reports/`. For the HTTP reports, extract the archive and open `evidence/index.html`. When an artifact expires, use the workflow history or reproduce the run locally.

[Getting started](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Getting-Started) · [Version-selection workflow history](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/regional-version-selection.yml) · [Summary workflow history](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/summary-validation.yml) · [Owner acceptance](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md)
