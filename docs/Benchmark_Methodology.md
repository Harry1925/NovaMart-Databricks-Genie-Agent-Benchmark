# Databricks Genie Benchmark Methodology

## Purpose

This benchmark compares three Databricks Genie configurations against the same NovaMart business dataset. The objective is to measure whether adding table metadata and business instructions improves the correctness and consistency of business answers.

## Agent variants

| Agent | Configuration | Intended comparison |
|---|---|---|
| `NovaMart_DB_Agent_1_Basic` | Tables/schema context only | Baseline performance without curated metadata |
| `NovaMart_DB_Agent_2_Metadata` | Table and column descriptions | Effect of business metadata |
| `NovaMart_DB_Agent_3_Advanced` | Metadata plus custom instructions | Effect of explicit business definitions and query guidance |

All three agents use the same ten NovaMart tables. The benchmark contains 21 primary questions divided into Easy, Medium, and Hard sections, plus six semantic variants.

## Evaluation principles

1. **Use the same benchmark intent across agents.** A result should not be considered comparable if the question meaning or data scope changes.
2. **Validate the number, not just the narrative.** Compare returned values with the agreed KPI reference.
3. **Inspect SQL where available.** A matching number is stronger evidence when the SQL also uses the correct grain, join logic, date logic, and denominator.
4. **Separate first response from corrected response.** If a Genie answer is rerun or corrected, retain both outcomes and state which one is used for the final score.
5. **Do not silently mark incomplete answers correct.** A missing state, category, month, or requested breakdown is a completeness issue even if the displayed subset is accurate.
6. **Treat semantic variants as robustness tests.** They test whether rephrasing changes the answer, not whether the agent can answer a different KPI.
7. **Record unsupported evidence as unverified.** Do not infer a pass/fail result from a report summary when the actual run transcript is unavailable.

## Scoring

The primary benchmark has 21 questions. Accuracy is:

`Correct primary answers / 21 × 100`

Semantic variants are tracked separately and should not be silently added to the 21-question denominator. Where a response is partially correct, record the reason and decide the pass/fail classification using the same completeness standard for every agent.

## Known benchmark caveats

- Some historical conversation records contain summaries but not the complete Genie transcript or SQL. Those entries are marked as evidence-limited in the agent reports.
- Agent 2 had at least one initial response requiring a corrected rerun (M05 denominator interpretation). The final score must therefore be read alongside the rerun note.
- Agent 3's final question-level score was not yet verified in the available evaluation record when this documentation was prepared.
