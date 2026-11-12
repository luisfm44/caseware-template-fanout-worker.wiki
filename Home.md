# Caseware Template Publish Fan-out Worker

The Java 25 and Spring Boot 4.1.2 worker plans jobs for a template publication, saves jobs and page progress in PostgreSQL, and limits the number of concurrent downstream operations. Each job uses a stable operation ID to recover after a restart or a lost reply.

## Start here

- [Getting started](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Getting-Started) builds the JAR, runs the PostgreSQL tests and checks the demo report.
- [Regional version-selection tests](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Regional-Version-Selection-Tests) runs the HTTP mockup and shows the local and GitHub Actions reports.
- [Contributor workflow](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Contributor-Workflow) covers issue creation, branch names, the project board and pull requests.
- [Code quality and CI](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Code-Quality-and-CI) explains the 100% coverage policy and how to read each workflow result.
- [Architecture](https://github.com/luisfm44/caseware-template-fanout-worker/wiki/Architecture) traces the Java runtime and shows how it fits into the proposed regional design.

## Keep the documentation current

The [repository README](https://github.com/luisfm44/caseware-template-fanout-worker/blob/1865395888d7f92b9f1ce391c01d563b4fd95033/README.md) and [versioned documentation](https://github.com/luisfm44/caseware-template-fanout-worker/tree/1865395888d7f92b9f1ce391c01d563b4fd95033/docs) are the source of truth. When a pull request changes a contract, command, diagram, coverage rule or workflow, update the repository source in that pull request. Then update the corresponding Wiki page and verify the page, sidebar and source links. Source links for Issue #9 point to the reviewed documentation revision. When updating a page, refresh its links to the corresponding files on `main` or to the revision under review. Wiki edits are recorded separately in the Wiki's Git history.

[Caseware project board](https://github.com/users/luisfm44/projects/2) · [Wiki documentation issue](https://github.com/luisfm44/caseware-template-fanout-worker/issues/9)
