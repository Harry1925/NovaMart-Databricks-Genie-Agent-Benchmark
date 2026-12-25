# Databricks Genie Benchmark Methodology

## Purpose

This benchmark compares three Databricks Genie configurations against the same NovaMart business dataset. The objective is to measure whether table metadata and explicit business instructions improve the correctness, completeness, and consistency of business answers.

## Agent variants

| Agent | Configuration | Intended comparison |
|---|---|---|
| `NovaMart_DB_Agent_1_Basic` | Tables/schema context only | Baseline without curated metadata |
| `NovaMart_DB_Agent_2_Metadata` | Table and column descriptions | Effect of business metadata |
| `NovaMart_DB_Agent_3_Advanced` | Metadata plus custom instructions | Effect of explicit business definitions and query guidance |

All three agents use the same ten NovaMart tables.

## Benchmark structure

The tracked benchmark contains **21 question IDs**: Easy E01–E07, Medium M01–M07, and Hard H01–H07. Within these 21 IDs, **15 are base business questions and six are semantic variants**. The variants are E06, E07, M06, M07, H06, and H07, mapped respectively to E02, E05, M01, M04, H02, and H02. They are included in the 21-question tracked evaluation set and test robustness to rephrasing; they are not six additional KPI definitions.

## Evaluation principles

1. Use the same benchmark intent across agents.
2. Validate the number, not just the narrative.
3. Inspect SQL where available for correct grain, joins, date logic, and denominator.
4. Separate first responses from corrected/rerun responses.
5. Do not mark incomplete answers correct merely because the displayed subset is accurate.
6. Treat semantic variants as robustness tests against their mapped base KPI.
7. Mark unsupported evidence Unverified rather than guessing.

## Scoring

The recorded overall score denominator is **21 tracked question IDs**:

`Correct tracked answers / 21 × 100`

The six semantic variants are included in this denominator, not added on top. If reporting base-question performance separately, use the 15 base-question denominator and label it clearly. Report initial and final/rerun scores separately when possible.

## Known caveats

- Some historical records contain summaries but not complete Genie transcripts or SQL.
- Agent 1's recorded score is 19/21 (90.48%), with E06 and H02 identified as failures.
- Agent 2's final recorded score is 21/21 (100%), including corrected/rerun responses. M05 required a denominator correction and H01 required a complete state-level table.
- Agent 3's final question-level score was not verified in the recovered evaluation record.
- The question bank distinguishes exact wording preserved in prior notes from reconstructed documentation wording. Reconstructed text is not a verbatim historical transcript.
