# Project F.I.X. — Final Technical Brief and Postmortem

MAIE 6000C, Group 5

## 1. Executive summary

Project F.I.X. (Forecasting & Inventory Exceptions) helps an inventory planner at store S001 decide which of 20 products need replenishment and which sales or stock patterns warrant investigation. The Daily report compares stock on hand with forecast sales over each product’s replenishment lead time. The planner can inspect the underlying figures and record a decision. The Monthly report uses rules to identify sustained sales changes and recurring stockouts across two consecutive 28-day periods. [System design](../../docs/architecture.md#2-primary-workflow)

At the Week 13 checkpoint, a local end-to-end run with the trained model and SQLite saved forecasts for all 20 eligible products. The acceptance script approved one recommendation and retrieved the decision in a fresh API request. This verifies the path from historical input to a saved review. The checkpoint records partial acceptance for the hosted Railway/PostgreSQL deployment. [Recorded checkpoint evidence](README.md#recorded-evidence) · [Acceptance script](../../scripts/verify-local-demo.mjs)

## 2. Final architecture summary

The React dashboard communicates with a public FastAPI service. A separate Python worker claims pending jobs from the application database and calls a private FastAPI model service. Database job rows let the API acknowledge a request while inference continues. The database also connects each result to its source snapshots and any subsequent review. [Component architecture](../../docs/architecture.md#3-architecture-and-boundaries)

| Stage | What happens to the data |
| --- | --- |
| Ingest | The importer sends dated sales and inventory observations to the public API. The API saves historical snapshots and updates the current inventory view when a newer observation arrives. |
| Submit | The dashboard sends the store, analysis type and cutoff date to `POST /analysis-runs`. After validating coverage, the API saves a queued Run, a pending Job, the input snapshot references and the model and policy versions. It then returns HTTP 202 with both IDs. |
| Process | The worker claims the Job and runs diagnostics. For each eligible Daily product, it requests a forecast and commits the result, any review case and the progress update in one transaction. If a later product fails, earlier results remain available and the system blocks review of the incomplete run. |
| Review | The dashboard uses the Run ID to poll for status and retrieve saved results. A Case ID opens the matching review. The API records the planner’s decision, and correlated logs let a reviewer trace the work across services. |

Human review records an advisory decision. A separate scheduler updates inventory at the simulated 22:00 store close in Shanghai. It posts simulated sales and receipts and saves the resulting daily snapshots for subsequent analyses. [Settlement and review behavior](../../docs/operations.md#3-run-and-verify-the-two-workflows)

## 3. AI component in workflow context

The forecasting service loads two LightGBM quantile models trained offline across S001’s products. For each eligible product, the worker uses 29 consecutive daily snapshots through the cutoff to construct features including sales lags, rolling sales statistics, product ID and the product’s fixed, simulated lead time. The models estimate median (P50) and upper-quantile (P90) cumulative units sold over that lead time. Training on recorded sales limits what the forecasts can say about demand when shelves are empty. [Model manifest](../../ai/artifacts/s001-global-q-v1/manifest.json) · [AI integration decision](../../docs/adrs/003-ai-integration.md)

The service applies a P90 correction learned from validation errors for each lead time. On the held-out test set, actual cumulative sales fell at or below P90 in 93.58% of cases overall and 83.33% of three-day cases, below the 90% target for that subgroup. [Model evaluation](../../ai/reports/s001-global-q-v1/evaluation_report.json)

The worker converts the forecast into a recommendation using `ceil(max(0, P90 − stock at cutoff))`. In the checkpoint run for **15 November 2023**, P0001 had **82 units** on hand. Its three-day P50 was **424.04** and its P90 was **648.03**. The worker rounded the 566.03-unit shortfall up to **567 units** and saved a case for human review. This calculation ties the model output to the number the planner sees. [Reproducible product example](../../scripts/verify-local-demo.mjs)

## 4. Evidence-based evaluation

The [full evaluation](evidence-based-evaluation.md) reports the December acceptance run, regression tests, forecast benchmarks and diagnostic replay. After a local service restart, the API returned all 20 forecasts and the saved approval for 567 units. A second attempt to review the same case returned HTTP 409. These checks establish that a completed decision survives a restart. Recovery during an interrupted analysis remains an open problem. [Restart evidence](evidence/system-acceptance.txt)

## 5. Trade-off analysis

**Forecast coverage and inventory cost.** The P90 policy allows for sales above the median. On the validation split, calibration increased P90 coverage from 81.27% to 90.83% and widened the mean gap between P90 and P50 from 384 to 577 units. For P0001 in Section 3, the same replenishment rule would recommend 343 units at P50 and 567 units at P90. Whether the additional 224 units justify the holding cost depends on the value of lost sales. The evaluation measured neither cost. [Calibration results](../../ai/reports/s001-global-q-v1/evaluation_report.json) · [P0001 forecast](evidence/http-acceptance.txt)

**Job processing and recovery.** For one store and 20 products, the team chose a database queue to keep the Run and Job in one transaction and avoid operating a separate message broker. A broker-based task framework would provide built-in retries but require coordination between the database write and job submission. The current worker polls even when the queue is empty. Job claims have no expiry, so a worker crash after a claim can leave the Run in processing indefinitely. [Background processing decision](../../docs/adrs/002-background-processing.md)

**Local setup and hosted verification.** SQLite supports the full local workflow on one machine without a database server. The hosted API and worker share a PostgreSQL database with different locking rules. PostgreSQL migrations and concurrent job claims therefore require separate checks. The December regression suite skipped the dedicated PostgreSQL test, and hosted acceptance remains partial. [Database decision](../../docs/adrs/001-database-choice.md) · [Regression record](evidence/system-regression.txt)

## 6. Postmortem reflection

**Scope and milestones.** In [Week 4](../../docs/w04-reference/submissions/week04/README.md), we deferred Monthly scanning until the Daily workflow was reliable. By [Week 7](../week07/README.md), we could trace P0001 from its source snapshot to a saved decision. We reused that example to check the Daily workflow after adding Monthly diagnostics and a simulated store close. Purchasing remained outside the project scope. In the [December replay](evidence/system-acceptance.txt), approval left inventory unchanged and the scheduled close posted simulated sales and receipts.

**Daily cutoff selection.** At midterm, planners could select the [analysis date manually](https://github.com/ShawnZhang0318/FIX_dashboard/blob/80561152bdefaf4987dd0c1615cf5f59d213fc22/src/pages/AnalysisPage.jsx#L122). On [25 November](https://github.com/ShawnZhang0318/FIX_dashboard/commit/2b49612ce4c5d3b864454a5bc601888cb8e403fc), we switched new Daily requests to the browser’s current date. Before store close, the API could return HTTP 422 because the day’s snapshots were missing. Our [first fix](https://github.com/ShawnZhang0318/FIX_dashboard/commit/ec15c9830a1597b2f1ebb2a20660afc24a02f177) on 26 November selected the latest stored date. We overlooked partial imports, where a single product record could advance that date while the other 19 products still lacked observations.

Our [second fix](https://github.com/ShawnZhang0318/FIX_dashboard/commit/ea7b16d3d0fae37692fd31991e853a8a4f8324b8) later that day added a separate Daily cutoff to the API response. The dashboard uses the latest date with 29 consecutive days of observations for all 20 products and displays any newer record date separately. We should have tested both a partial update and an incomplete first import before automating date selection. If no complete window exists, the [Analysis page](../../src/pages/AnalysisPage.jsx) still falls back to the latest record date, which the [API](../../local_backend/service.py) can reject.

**Worker interruption.** We simulated a model error on the third product and verified that the first two results remained available while review stayed blocked. A worker crash can bypass this error handling. We identified the risk at midterm, but it remained unresolved at Week 13. Our restart check covered a completed Run. We should also have stopped the worker during processing to test whether another worker could resume the same Run. [Failure tests](../../local_backend/tests/test_flow.py) · [Recorded results](evidence/system-regression.txt)

## 7. Next steps

| Area | Proposed change | Verification |
| --- | --- | --- |
| Forecast accuracy and calibration | Review forecast errors by product and lead time. Start with three-day products, where [P90 coverage was 83.33%](evidence-based-evaluation.md#lead-time-forecast-quality). Use a new period of recorded sales to recalibrate P90. | Compare the current and revised forecasts on a later period held out from calibration. Check whether three-day coverage moves closer to 90% and report the change in the average P90–P50 gap. Track P50 WAPE against the 28-day baseline by lead time. |
| Daily cutoff | Disable Daily analysis when no usable cutoff exists and identify the missing history. | Browser tests should confirm that the displayed and submitted dates match for a complete import and a partial update. An incomplete first import should produce no Daily request. |
| Job recovery | Set an expiry time for each claim. Once it expires, allow a new worker to resume the Job and block writes from the original worker. | Stop the worker after it saves two forecasts. The same Daily Run should finish with exactly one forecast per eligible product and no duplicate cases. Review should remain blocked until completion. |
| Hosted deployment | Apply migrations to a disposable PostgreSQL database and require reviewer sign-in before a shared pilot. | With two workers polling for the same pending Job, only one should claim it. The hosted API should retain the review after restart and reject unauthorized decisions. |
| Replenishment policy | Compare order quantities based on P50 and P90 using independent historical sales records or newly collected store sales. Exclude [model-generated sales](../../local_backend/inventory_forecast.py) and the [simulated demo calendar](../../README.md). | Replay the same sales series with identical opening stock and receipt timing for both policies. Report simulated unmet sales and average stock by lead time. Flag periods when stockouts may have suppressed recorded sales. |

## AI Use Statement

### Sections 1–3

OpenAI Codex assisted with drafting these sections and cross-checking the example and coverage figures against the acceptance script and model evaluation report. During development, Codex also assisted with the frontend integration, mock data, tests and documentation. The team reviewed and revised the proposed workflow states and lead-time assumptions, and verified the local forecast-to-review path through the recorded acceptance run. [Development disclosure](../../docs/frontend-api-contract.md#ai-use) · [Team review record](../../docs/w04-reference/submissions/week04/README.md#ai-use-statement) · [Acceptance evidence](README.md#recorded-evidence)

See the [AI Use Statement for Sections 4–7](AI_USE_STATEMENT.md).
