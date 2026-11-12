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

With the same PostgreSQL service running, use this command to run the worker process and snapshot tests.

```sh
./mvnw -Ppostgres-integration -Dit.test=DurableWorkerProcessIT,PublicationSnapshotIT verify
```

The process suite uses two `postgres-worker` JVMs and a controlled HTTP downstream. It verifies recovery after process loss, both late settlement races, a slow status lookup, PostgreSQL connection recovery, a single applied effect per operation, the shared capacity limit and progress for a small firm with a ready backlog or slow pending status lookups. In the mixed case, the small firm reaches `APPLIED` using the free slot while the original large-firm reservations remain active. The snapshot suite verifies resume from a pinned source snapshot in a fresh process. [Process scenarios and assertions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/README.md#reproduce-the-postgresql-tests)

## Run two durable workers by hand

Follow the [two-JVM demo in the README](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/README.md#run-two-durable-workers-locally) to seed a fresh shared schema, start a loopback HTTP mock, launch two worker JVMs, and inspect their logs, the mock report and the PostgreSQL job states. Expect 12 terminal jobs and 12 effects. The measured peak stays within the configured limit of two.

## Run the reference API tests

Run the regional, summary and connected HTTP suites in one reactor. The connected suite starts the two Spring Boot reference servers on separate loopback ports and passes the exact offered pair between them through the test driver.

```sh
./mvnw -f examples/pom.xml -DfailIfNoTests=true clean test
```

[Regional tests and report](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Regional-Version-Selection-Tests) · [Summary tests and report](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/summary-validation/README.md) · [Connected tests and report](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/connected-reference-apis/README.md) · [All test evidence](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Test-Evidence)

## Troubleshoot a local run

- If Maven uses a different Java version, check `JAVA_HOME` and `./mvnw --version`.
- If PostgreSQL refuses the connection, check `docker compose ps`, port `55432` and the password associated with the volume.
- If macOS file metadata interferes with a build on an external drive, pass `-Dfanout.build.directory=/private/tmp/caseware-fanout-target` to Maven and use the same directory in the JAR path.

[Canonical run instructions and report fields](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/README.md#postgresql-integration-tests-and-executable-demo) · [Compose configuration](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/compose.yaml) · [Code quality and CI](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Code-Quality-and-CI)
