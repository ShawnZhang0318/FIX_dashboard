# AI Use Statement

**Project F.I.X. · MAIE 6000C · Group 5**

## Tool and scope

We used OpenAI Codex to draft and merge the seven sections of the [final technical brief](final-technical-brief.md), inspect project history and implementation, run local tests and workflow checks, and compare reported figures with saved outputs. Codex also assisted with frontend integration, synthetic fixtures, tests and documentation during development. [Development disclosure](../../docs/frontend-api-contract.md#ai-use)

## Team verification and editorial decisions

At the Week 13 checkpoint, we verified the local workflow from source snapshots to saved forecasts and a retrievable approval. We checked that approval preserved stock, Monthly analysis produced diagnostics without forecast rows, and exported log IDs matched the paged results. The checkpoint recorded 53 passing Python tests, one PostgreSQL skip and 43 passing frontend tests. We kept hosted acceptance explicitly partial. [Checkpoint evidence](README.md#recorded-evidence)

We revised the proposed workflow states, lead-time assumptions and project scope during design. During report review, we expanded the evaluation to cover system behavior, test outcomes and failure handling. We consolidated the findings in Section 4 and retained the original logs and screenshots as supporting evidence. [Design review](../../docs/w04-reference/submissions/week04/README.md#ai-use-statement) · [Final evaluation](final-technical-brief.md#4-evidence-based-evaluation)

Codex ran the December replay and checked the draft against the recorded API responses, test summaries and archived forecast benchmarks. The team is responsible for reviewing the observed behavior, test outcomes and final wording before submission. [Workflow output](evidence/http-acceptance.txt) · [Settlement and restart](evidence/system-acceptance.txt) · [Python tests](evidence/python-tests.txt) · [Frontend tests](evidence/frontend-tests.txt) · [Forecast metrics](../../ai/reports/s001-global-q-v1/evaluation_report.json)
