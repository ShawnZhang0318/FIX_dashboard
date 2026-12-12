# Evidence-based evaluation

**Project F.I.X. · MAIE 6000C · Group 5**

F.I.X. is a bilingual inventory planning workspace for store S001 and its 20 products. It combines inventory and sales history, asynchronous Daily forecasts and Monthly diagnostics, an advisory review queue, operational logs, and a simulated inventory close. On 12 December 2026, local acceptance at application revision `b1f4b0a` traced source observations through the public API, SQLite, a background worker and the private LightGBM service to persisted outcomes. [Initial acceptance](evidence/http-acceptance.txt) · [Restart and settlement acceptance](evidence/system-acceptance.txt)

## What was built and how it worked in verification

| System capability | How it works | What was observed |
| --- | --- | --- |
| Inventory and operations dashboard | The React dashboard reads inventory, sales, stored coverage, analysis results and cases through the public API. The API exposes the latest recorded date and the latest usable analysis cutoff. The dashboard shows when those dates differ. | Vite preview served the dashboard entry, JavaScript module and runtime configuration with HTTP 200. The public API accepted the configured preview origin. The historical import exposed 20 products with a usable cutoff of 1 January 2024. [Overview screenshot](../../docs/images/overview.jpg) · [HTTP checks](evidence/system-acceptance.txt) |
| Snapshot ingestion and history | The CSV importer checks the source hash and sends observations in batches. Each batch commits dated snapshots and updates current inventory when the incoming observation is newer. | The importer verified and inserted 14,620 S001 rows. A Daily request for 2 January 2024, before the settlement replay added that date, returned HTTP 422 with 0 of 20 required cutoff snapshots. Regression tests checked rollback for an invalid batch and preservation of current stock on backfill. [Import and rejection](evidence/http-acceptance.txt) · [Regression output](evidence/system-regression.txt) |
| Daily forecasting and advice | The public API freezes snapshot references and model and policy versions in a Run and Job before responding. The worker claims the Job, runs diagnostics for all SKUs, and sends features from 29 days of history to the private AI service for eligible products. The order policy rounds the positive difference between P90 and cutoff stock up to whole units. | The 15 November 2023 Run and Job completed with 20 forecasts and 20 SKU diagnostics. P0001 linked to its cutoff snapshot with 82 units in stock. Its three-day P50 and P90 were 424.04 and 648.03, so the case recommended 567 units. [Daily run output](evidence/http-acceptance.txt) · [Acceptance assertions](../../scripts/verify-local-demo.mjs) |
| Monthly diagnostics | The worker compares successive 28-day windows and saves SKU findings on the Run. The dashboard shows sustained sales changes, recurring stockouts, and checks with limited evidence. | The same cutoff returned HTTP 202 and completed with 20 SKU diagnostics, zero forecast rows and zero review cases. P0001 averaged 145.79 sales per day recently versus 129.14 previously. Two weeks met the high-sales condition, below the three-week rule. The archived screenshot shows a separate Monthly run dated 1 January 2024. [Monthly run output](evidence/http-acceptance.txt) · [Monthly screenshot](../../docs/images/monthly-analysis.jpg) |
| Human review and traceability | A reviewer records an advisory decision against a completed case. Outcome, quantity and reviewer label are saved with the case. Run and Job IDs connect API, worker and AI events, and the log query freezes the matching set for pagination and export. | After a service restart, the API returned the original Run and all 20 forecasts, along with P0001’s approval for 567 units. The approval left inventory unchanged. An attempted second review returned HTTP 409. The daily acceptance compared 180 paged and exported event IDs, including 20 completed model forecasts. [Review and export](evidence/http-acceptance.txt) · [Restart readback](evidence/system-acceptance.txt) |
| Scheduled inventory simulation | At the configured closing time, the worker estimates one day’s sales from lead-time P50 and uses P90 to set the stock target. Recorded sales are capped at opening stock. Simulated receipts bring remaining stock up to the target. The day’s receipt, inventory and dated snapshots commit together. | With the replay clock set to 2 January 2024 in Asia/Shanghai, nothing posted at 21:59 and the 22:00 invocation closed all 20 products using the live model. P0001 reconciled as **223 opening − 135 sold + 487 received = 575 closing**. Repeating the close returned the same receipt. The public API returned 20 snapshots and 20 current balances matching the receipt for every SKU. [Controlled-clock and API output](evidence/system-acceptance.txt) |

## Runtime and failure behavior

The saved timestamps for the 20-product Daily run show **2.17 seconds** from Run creation to completion, of which **0.17 seconds** elapsed before processing started. This was one local run with an already loaded model. Throughput, tail latency and performance under concurrent load remain unmeasured. [Run timestamps](evidence/system-acceptance.txt)

Controlled backend and integration tests exercised duplicate job claims, frozen inputs, model failures and concurrent settlement. If inference failed after some results had committed, those results remained available and the API blocked review of the failed run. Concurrent attempts to close the same day produced one saved settlement. A worker process that crashes after claiming a job can still leave it in processing because there is no automatic claim recovery. [System regression output](evidence/system-regression.txt) · [Operations guide](../../docs/operations.md)

The full Python regression run recorded **53 passed, 1 skipped**. The frontend suite recorded **43 passed**, including API response checks and display logic for missing history. Deployment validation covered local SQLite and HTTP delivery of the dashboard. The screenshots document the existing interface. The December run exercised the API and served UI assets without driving browser clicks. PostgreSQL, the hosted stack and the separate simulated calendar import remain outside this run. The build used installed Vite 8.3.4. The repository lockfile specifies Vite 5.4.21. [Python output](evidence/python-tests.txt) · [Frontend output](evidence/frontend-tests.txt) · [Build output](evidence/vite-build.txt)

## Lead-time forecast quality

The archived evaluation used 2,040 held-out forecasts for the 20 S001 products. Forecast origins ran from 1 September through 11 December 2023. Each target summed recorded unit sales from the day after the cutoff through the product’s lead time, which was a simulated configuration. Training labels ended by 30 April 2023, calibration labels by 31 August 2023, and test labels by 1 January 2024. Both baselines extrapolated the trailing daily sales mean over the same lead time and were scored on the same test rows. [Evaluation output](../../ai/reports/s001-global-q-v1/evaluation_report.json) · [Split and metric code](../../ai/notebooks/train_s001_colab.ipynb) · [Model manifest](../../ai/artifacts/s001-global-q-v1/manifest.json)

| Forecast on the held-out split | WAPE | MAE (units) | P90 coverage |
| --- | ---: | ---: | ---: |
| 7-day trailing mean × lead time | 29.56% | 444.41 | — |
| 28-day trailing mean × lead time | 21.26% | 319.52 | — |
| LightGBM, calibrated quantile model | **19.82%** | **297.86** | 93.58% |

WAPE divides total absolute error by total observed sales, and MAE averages absolute error per forecast. Both score the model’s P50 in this table. LightGBM reduced WAPE by **1.44 percentage points** and MAE by **21.66 units** against the stronger 28-day baseline. P90 coverage is the share of observed totals at or below the upper forecast. The baselines produced point estimates only. [Evaluation output](../../ai/reports/s001-global-q-v1/evaluation_report.json)

| Lead time | Test forecasts | P50 WAPE | P90 coverage |
| --- | ---: | ---: | ---: |
| 3 days | 408 | 40.17% | **83.33%** |
| 7 days | 408 | 25.77% | 95.83% |
| 10 days | 408 | 23.42% | 94.61% |
| 14 days | 408 | 17.80% | 95.59% |
| 21 days | 408 | 14.39% | 98.53% |

Observed sales exceeded P90 in one in six three-day forecasts despite 93.58% coverage overall. On the validation data used for calibration, coverage rose from 81.27% to 90.83% while the average P90–P50 gap widened from 384 to 577 units. The test cohorts contain different products with fixed lead times, so SKU mix can contribute to the differences. Adjacent lead-time targets overlap, and all samples come from one store. Recorded sales can understate demand during a stockout. These results support a comparison on this dataset. Inventory service levels, ordering costs and performance at another store remain unmeasured. [Evaluation output](../../ai/reports/s001-global-q-v1/evaluation_report.json) · [Calibration record](../../ai/artifacts/s001-global-q-v1/calibration.json) · [Product lead times](../../ai/artifacts/s001-global-q-v1/manifest.json)

## Diagnostic rule replay

The offline replay ran the shipped `s001-diagnostics-v1` policy on the S001 source CSV for each of 123 cutoffs from 1 September 2023 through 1 January 2024. Each mode evaluated 2,460 SKU-cutoff pairs. The Monthly mode was replayed at daily cutoffs to observe the rule as its window moved. These counts describe flag frequency across overlapping windows. [Command and counts](evidence/diagnostic-replay.txt) · [Daily output](evidence/daily-diagnostics.ndjson) · [Monthly output](evidence/monthly-diagnostics.ndjson)

| Rule | Flagged SKU-cutoff pairs | Share |
| --- | ---: | ---: |
| Daily high sales | 332 | 13.50% |
| Daily persistent zero stock | 0 | 0.00% |
| Monthly persistent high sales | 186 | 7.56% |
| Monthly persistent low sales | 113 | 4.59% |
| Monthly long stockout | 0 | 0.00% |

The Daily flags involved 20 distinct products and the Monthly flags involved 19. No stockout rule fired in this slice. The regression suite includes constructed stockout cases, which exercise trigger logic under controlled inputs. The historical replay had no adjudicated anomaly labels, so precision, recall and the operational value of investigating a flag remain unknown. [Rule tests](../../ai/tests/test_daily_monthly.py) · [Python test output](evidence/python-tests.txt)
