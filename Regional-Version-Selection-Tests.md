# Regional version-selection tests

The regional mock starts a Spring Boot HTTP server on a dynamic loopback port and exercises **21 scenarios**. Synthetic fixtures supply the regional catalog and engagement manager. The reference API computes each offer and its summary version pair. [Initial version-selection issue](https://github.com/luisfm44/caseware-template-fanout-worker/issues/26) · [Offer receipt issue](https://github.com/luisfm44/caseware-template-fanout-worker/issues/34)

## Make a decision with the offer receipt

`GET /engagements/{id}/offer` returns an eligible offer's `receiptId` together with its version pair. Send that ID as `{"receiptId":"<offer-id>"}` to `POST /engagements/{id}/apply` or `POST /engagements/{id}/decline`. The simulated engagement manager checks the file, firm, revision, catalog epoch and version pair during admission. A stale receipt returns `409`. Retrying the same action for an already accepted decision replays its result. The summary view receipt separately pins the localized artifact that was viewed. [Versioned receipt contract](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/regional-version-selection/README.md#make-a-decision-with-the-original-receipt)

## Run locally

With JDK 25 and an up-to-date checkout of `main`, run the following command from the repository root.

```sh
./mvnw -f examples/regional-version-selection/pom.xml -DfailIfNoTests=true clean test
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

Open the **Verify and scan** run or a manual regional workflow run. Download the `regional-version-selection-e2e` artifact from the Artifacts section, extract it and open `evidence/index.html`. GitHub keeps each HTTP report artifact for 30 days. [Main workflow history](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/ci.yml) · [Standalone regional workflow](https://github.com/luisfm44/caseware-template-fanout-worker/actions/workflows/regional-version-selection.yml)

[Verified report from `main`](https://github.com/luisfm44/caseware-template-fanout-worker/actions/runs/43142807632/artifacts/13910591752) · [Screenshots from the initial #26 suite](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/evidence/issue-26/README.md) · [Versioned run instructions](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/regional-version-selection/README.md)

The connected suite also exercises passing the offered pair to summary validation over HTTP. Regional acceptance requires a separate run with the deployed service dependencies when a regional environment exists. [Connected test guide](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/examples/connected-reference-apis/README.md) · [Regional acceptance criteria](https://github.com/luisfm44/caseware-template-fanout-worker/blob/main/docs/owner-acceptance.md#regional-updates-api)
