# Code quality and CI

Worker Java changes must preserve **100% line and branch coverage in JaCoCo** and **100% overall coverage in SonarQube**. The unit and PostgreSQL integration suites supply worker coverage. The HTTP workflows verify the reference APIs independently and together.

## When the workflows run

| Job | When | What it checks or produces |
| --- | --- | --- |
| `verify` | Pull requests targeting `main`, pushes to `main` and manual runs of **Verify and scan** | Requires successful worker quality, regional version selection, summary validation and connected HTTP results. |
| `security` | Same events as `verify` | Trivy scans Maven dependencies and tracked files. High and critical findings fail the check. |
| `quality` | Same events as `verify` | Runs the worker unit and PostgreSQL integration suites, builds the JAR, enforces JaCoCo and waits for SonarQube. Publishes `worker-and-test-results` and `sonarqube-quality`. |
| Regional version selection, summary validation and connected HTTP | Called by **Verify and scan** or run individually by manual dispatch | Each workflow publishes HTML scenario reports and Surefire XML. |
| `smoke` | Manual runs of **Run local deployment demo** | Builds and runs the JAR against PostgreSQL, verifies the expected demo counts, and uploads `fanout-demo.json`. |

[Verified test and coverage reports](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence)

`verify` and `security` are the required pull request checks. Open the automatic PR run to inspect `quality` and all three HTTP workflows. On pull requests, SonarQube uses an isolated temporary project. For a normal manual run, leave `prove_gate_failure` unchecked.

## Understand a red Quality Gate

The optional `prove_gate_failure` input intentionally runs unit tests only and submits the resulting lower coverage to an isolated SonarQube project. SonarQube rejects coverage below 100%. The failed `quality` result also fails `verify`. Use a normal run as merge evidence.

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
