# NovaMart – Databricks Genie Agent Benchmark

Evaluation and validation of Databricks Genie agents using the NovaMart benchmark dataset.

## Project overview

This repository documents a controlled comparison of three Databricks Genie agent configurations:

| Agent | Configuration |
|---|---|
| Agent 1 – Basic | Tables and schema context only |
| Agent 2 – Metadata | Table and column descriptions |
| Agent 3 – Advanced | Metadata plus custom instructions |

The benchmark evaluates how configuration and business context affect answer accuracy, consistency, and query interpretation.

## Dataset

The benchmark uses the NovaMart dataset with 10 tables:

- category_translation
- customers
- delivery_performance
- geolocation
- order_items
- order_payments
- order_reviews
- orders
- products
- sellers

## Benchmark approach

The evaluation uses business-style questions across Easy, Medium, and Hard difficulty levels, with semantic variants to test whether agents interpret differently phrased questions consistently.

Results should distinguish:
- First response from corrected or rerun responses
- Exact KPI accuracy from explanation quality
- Delivered-order denominators from total-order denominators
- Product revenue from payment value

## Key business definitions

- **Total orders:** 99,441
- **Unique customers:** 96,096, counted using `customer_unique_id`
- **Product revenue:** `SUM(order_items.price)`, excluding freight
- **Average order value (AOV):** product revenue divided by distinct orders containing items; benchmark value **$137.75**
- **Late delivery rate:** late delivered orders divided by eligible delivered orders; benchmark value **8.11%**
- **Repeat customers:** customers with at least two distinct orders; benchmark value **2,997 (3.12%)**

These definitions are the benchmark reference and should be applied consistently when validating agent responses.

## Repository contents

Reports, benchmark questions, result evidence, KPI definitions, and usage analysis will be added as the evaluation artifacts are finalized.

## Evidence and reporting standard

Published results should be traceable to the corresponding Genie response, generated SQL where available, and supporting benchmark calculation. Any rerun or correction should be clearly identified rather than silently replacing the initial result.
