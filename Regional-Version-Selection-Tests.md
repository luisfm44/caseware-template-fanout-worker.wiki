# Regional version-selection tests

The [regional mockup for issue #26](https://github.com/luisfm44/caseware-template-fanout-worker/issues/26) starts a Spring Boot HTTP server on a dynamic loopback port. The suite exercises 13 scenarios through 35 real HTTP requests. Synthetic fixtures supply the regional catalog and engagement manager. The reference API computes each offer and its summary version pair.

## Run locally

Install JDK 25. While the change is under review, switch to the [issue branch](https://github.com/luisfm44/caseware-template-fanout-worker/tree/feature/issue-26-regional-version-selection). From the repository root, run the following commands.

```sh
git fetch origin
git switch feature/issue-26-regional-version-selection
./mvnw -f examples/regional-version-selection/pom.xml test
```

On Windows, use `mvnw.cmd` with the same Maven arguments. The suite starts and stops the local HTTP server.

## Generate and open the HTML report

After Maven finishes, run the following command from the repository root with Python 3.

```sh
python3 examples/regional-version-selection/tools/render_evidence.py \
  examples/regional-version-selection/target/surefire-reports/TEST-io.github.luisfm44.caseware.regional.RegionalVersionSelectionHttpTest.xml \
  examples/regional-version-selection/target/evidence
```

Open `examples/regional-version-selection/target/evidence/index.html` in a browser. The index links to each scenario and its fixture changes, HTTP requests, response codes, and response bodies. Generate the report after failed runs to inspect any recorded failures.

## Find the GitHub Actions report

Open a completed run of the [Regional version-selection workflow](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/regional-version-selection.yml). Download the `regional-version-selection-e2e` artifact from the run's Artifacts section, extract it, and open `evidence/index.html`. GitHub keeps each report artifact for 30 days.

[Download the verified HTML report](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43130872911/artifacts/13905271607) · [Scenario screenshots](https://github.com/luisfm44/caseware-template-fanout-worker/blob/feature/issue-26-regional-version-selection/docs/evidence/issue-26/README.md) · [Versioned run instructions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/feature/issue-26-regional-version-selection/examples/regional-version-selection/README.md)

The report records behavior against the reference API. Closing issue #26 requires a test run against the regional service's implementation and a link to its CI result.
