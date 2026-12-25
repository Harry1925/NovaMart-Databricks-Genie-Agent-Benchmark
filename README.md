# NovaMart – Databricks Genie Agent Benchmark

Evaluation and validation of Databricks Genie agents using the NovaMart benchmark dataset.

## Project overview

This repository documents a controlled comparison of three Databricks Genie configurations:

| Agent | Configuration |
|---|---|
| Agent 1 – Basic | Tables and schema context only |
| Agent 2 – Metadata | Table and column descriptions |
| Agent 3 – Advanced | Metadata plus custom instructions |

The benchmark examines how configuration and business context affect answer accuracy, completeness, and interpretation.

## Dataset

The benchmark uses these 10 NovaMart tables: `category_translation`, `customers`, `delivery_performance`, `geolocation`, `order_items`, `order_payments`, `order_reviews`, `orders`, `products`, and `sellers`.

## Benchmark structure

The evaluation tracks 21 question IDs across Easy, Medium, and Hard sections. The set contains 15 base business questions and six semantic variants that test whether the agents preserve KPI meaning when a client asks the same question differently.

## Current recorded comparison

| Agent | Configuration | Recorded result |
|---|---|---:|
| Agent 1 – Basic | Tables only | **19/21 (90.48%)** |
| Agent 2 – Metadata | Table and column descriptions | **21/21 (100%) final, including corrected/rerun answers** |
| Agent 3 – Advanced | Metadata plus custom instructions | **Final score not verified in recovered evidence** |

Read [Cross-Agent Comparison](docs/Cross_Agent_Comparison.md) for failure patterns and score qualifications. Agent 3's richer configuration is not proof of a higher score without its final run tracker.

## Business KPI reference

- **Total orders:** 99,441
- **Unique customers:** 96,096, counted using `customer_unique_id`
- **Product revenue:** $13,591,643.70 using `SUM(order_items.price)`, excluding freight
- **AOV:** $137.75 = product revenue / 98,666 orders containing items
- **Late delivery rate:** 8.11% = 7,827 late / 96,476 eligible delivered orders
- **Repeat customers:** 2,997 of 96,096 unique customers (3.12%)
- **One-time customers:** 93,099 (96.88%)

Full definitions and denominator rules are in [Business KPI Definitions](docs/Business_KPI_Definitions.md).

## Documentation index

- [Benchmark methodology](docs/Benchmark_Methodology.md)
- [Business KPI definitions](docs/Business_KPI_Definitions.md)
- [Complete benchmark question bank](benchmark/Benchmark_Question_Bank.md)
- [Cross-agent comparison and failure analysis](docs/Cross_Agent_Comparison.md)
- [Agent 1 – Basic report](docs/agents/Agent_1_Basic_Report.md)
- [Agent 2 – Metadata report](docs/agents/Agent_2_Metadata_Report.md)
- [Agent 3 – Advanced report](docs/agents/Agent_3_Advanced_Report.md)
- [Databricks usage analysis](usage-analysis/Databricks_Usage_Analysis.md)

## Validation and evidence policy

Every result should preserve the exact prompt, full Genie response, generated SQL where available, expected benchmark value, actual value, pass/fail classification, rerun status, and screenshot/export evidence. First responses and corrected responses must not be silently merged.

The question bank labels wording reconstructed from evaluation notes. Do not present reconstructed wording as an exact historical Genie transcript. Do not invent missing SQL, screenshots, or question-level scores.
