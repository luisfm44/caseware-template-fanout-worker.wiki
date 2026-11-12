# Code quality and CI

Worker Java changes must preserve **100% line and branch coverage in JaCoCo** and **100% overall coverage in SonarQube**. The combined coverage comes from the unit and PostgreSQL integration suites. Add behavior assertions for the code and branches you introduce. The historical baseline for Issue #12 recorded 48 tests, 353 of 353 lines and 111 of 111 branches covered.

## When the workflows run

| Job | When | What it checks or produces |
| --- | --- | --- |
| `verify` | Pull requests targeting `main`, pushes to `main`, and manual runs of **Verify and scan** | Runs the unit and PostgreSQL integration tests, builds the executable JAR, and publishes test reports. |
| `security` | Same events as `verify` | Trivy scans Maven dependencies and tracked files. High and critical findings fail the check. |
| `quality` | Pushes to `main` and manual runs of **Verify and scan** | Builds the combined JaCoCo report, checks that no lines or branches are missed, and waits for the SonarQube Quality Gate. The run summary and `sonarqube-quality` artifact contain the results. |
| `smoke` | Manual runs of **Run local deployment demo** | Builds and runs the JAR against PostgreSQL, verifies the expected demo counts, and uploads `fanout-demo.json`. |
| `e2e` | Pushes on any branch and pull requests targeting `main` when the regional example, its workflow or the Maven Wrapper changes, plus manual runs of **Regional version selection E2E** | Runs the reference API through HTTP and publishes the HTML scenario report and Surefire results as `regional-version-selection-e2e`. |
| `e2e` | Changes to the summary example, shared report renderer, its workflow or Maven Wrapper, plus manual **Summary validation E2E** runs | Runs the reference summary API over HTTP and uploads `summary-validation-e2e`. |

[Verified test and coverage reports](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence)

`verify` and `security` are the required pull request checks. When viewing a PR run triggered by `pull_request`, expect `quality` to appear as **Skipped**. To validate coverage before merge, run **Verify and scan** manually against the PR branch with `prove_gate_failure` cleared.

## Understand a red Quality Gate

The optional `prove_gate_failure` input intentionally runs unit tests only and submits the resulting lower coverage to an isolated SonarQube project. The historical probe for Issue #12 reported 52.2% and exited with code 1 because coverage was below the 100% floor. Use the normal run with both test suites as merge evidence.

Open the run summary and compare the **Mode**, **Quality Gate**, **Coverage** and **Scanner exit code**. For a normal run, expect `OK`, 100% coverage and exit code 0. Inspect the per-class JaCoCo HTML report when coverage drops.

## Reproduce the normal quality run locally

Use JDK 25, Docker Compose, Bash, `curl`, `jq` and `openssl`.

```sh
export FANOUT_DB_PASSWORD='your-local-password'
docker compose up -d --wait
./mvnw -Ppostgres-integration,coverage -DfailIfNoTests=true clean verify
bash scripts/run-sonarqube.sh
docker compose down
```

Open `target/site/jacoco/index.html` and `target/sonar-quality/summary.md`. By default the script starts a disposable SonarQube Community Build instance. For connection settings and a persistent server, see the versioned quality guide.

[Canonical pipeline guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/pipelines.md) · [Coverage and SonarQube configuration](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/code-quality.md) · [Verify and scan workflow](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/.github/workflows/ci.yml) · [Demo workflow](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/.github/workflows/demo.yml) · [Regional version-selection test guide](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Regional-Version-Selection-Tests)
