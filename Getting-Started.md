# Getting started

The application uses Java 25, Spring Boot 4.1.2, PostgreSQL 18.6 and the Maven Wrapper. Install JDK 25 and Docker with Compose, then run these commands from the repository root. The wrapper downloads the Maven version pinned by the repository.

## Build and test

```sh
./mvnw --version
./mvnw -DfailIfNoTests=true verify
```

This runs the unit tests and builds `target/template-fanout-worker.jar`. Windows users can use `mvnw.cmd`.

## Run the PostgreSQL integration tests and demo

Choose a local PostgreSQL password and export it in the terminal where you run Compose and Maven. Use the same password when reusing a previously initialized Compose volume.

```sh
export FANOUT_DB_PASSWORD='your-local-password'
docker compose up -d --wait
./mvnw -Ppostgres-integration -DfailIfNoTests=true verify
java -jar target/template-fanout-worker.jar --spring.profiles.active=demo --demo.report=target/fanout-demo.json
cat target/fanout-demo.json
docker compose down
```

Compose publishes PostgreSQL at `127.0.0.1:55432`. The demo creates and removes its own PostgreSQL schema. The Compose volume persists when the service stops.

The expected report has seven submitted and completed jobs, seven dispatch attempts and applied effects, four committed pages, a peak of three in-flight operations against a limit of three, zero duplicate effects, and one reconciliation.

## Verify durable execution across two JVMs

With the same PostgreSQL service running, use this command to isolate the multi-process suite.

```sh
./mvnw -Ppostgres-integration -Dit.test=DurableWorkerProcessIT,PublicationSnapshotIT verify
```

The suite launches two `postgres-worker` JVMs and uses a controlled HTTP downstream. It verifies recovery after process loss, a single applied effect per operation, the shared capacity limit and a turn for a small firm while a large firm still has pending jobs.

## Run the two reference APIs

The [regional version-selection test guide](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Regional-Version-Selection-Tests) covers the standalone HTTP suite, the local HTML report, and the GitHub Actions artifact.

The summary validation suite starts its own Spring Boot server, checks approved hashes and promotion decisions, and retrieves the original view receipt.

```sh
./mvnw -f examples/summary-validation/pom.xml -DfailIfNoTests=true clean test
```

[Generate the summary report](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/summary-validation/README.md) · [All test evidence](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence)

## Troubleshoot a local run

- If Maven uses a different Java version, check `JAVA_HOME` and `./mvnw --version`.
- If PostgreSQL refuses the connection, check `docker compose ps`, port `55432` and the password associated with the volume.
- If macOS file metadata interferes with a build on an external drive, pass `-Dfanout.build.directory=/private/tmp/caseware-fanout-target` to Maven and use the same directory in the JAR path.

[Canonical run instructions and report fields](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/README.md#postgresql-integration-tests-and-executable-demo) · [Compose configuration](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/compose.yaml) · [Code quality and CI](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Code-Quality-and-CI)
