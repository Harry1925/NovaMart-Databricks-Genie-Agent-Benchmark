# Cross-Agent Validation Summary

## Executive comparison

| Agent | Configuration | Primary benchmark result | Semantic variants | Evidence qualification |
|---|---|---:|---|---|
| Agent 1 – Basic | Tables only; no curated metadata or custom instructions | **19/21 (90.48%)** | Mixed: E06 failed; H07 was recorded correct | Two customer-identity failures recorded; complete run-level SQL/transcripts not recovered |
| Agent 2 – Metadata | Table and column descriptions; no custom instructions or example questions | **21/21 (100%) final** | **6/6 recorded correct** | Final score includes corrected/rerun answers; M05 and H01 needed correction/completion |
| Agent 3 – Advanced | Table and column metadata plus advanced custom instructions | **Not verified** | Not verified | Final question-level result tracker was not present in recovered records |

## Interpretation

The available results show a progression from 90.48% for the tables-only baseline to a recorded final 100% for the metadata-enabled configuration. Agent 2's score must be qualified: the M05 denominator interpretation was corrected on rerun, and H01 required a complete state-level result after an initially incomplete answer.

Agent 3 has the richest configuration, but no verified final score is available in the recovered evidence. It would be misleading to claim that Agent 3 outperformed Agent 2 based only on its configuration.

## Failure patterns and business reasons

### 1. Customer identity and grain

The central customer-analysis issue is the distinction between `customer_id` and `customer_unique_id`.

- Benchmark unique customer base: **96,096**.
- Counting distinct order-level `customer_id` values in `orders` returns **99,441** in this dataset.
- Repeat customers must be identified by counting distinct orders for each `customer_unique_id`.
- A repeat customer has at least two distinct orders.

This issue was recorded for Agent 1's E06 and H02 failures. The error is not a minor formatting issue: it changes the entity being counted and invalidates repeat-customer analysis.

### 2. Delivery-rate denominator

The benchmark late-delivery percentage is calculated only over eligible delivered orders:

`7,827 late delivered orders / 96,476 eligible delivered orders = 8.11%`.

Dividing by all 99,441 orders gives 7.87%, which answers a different denominator question. Agent 2's initial M05 response needed correction to use the agreed delivered-order denominator.

### 3. Completeness of grouped output

H01 asks for state-level average delivery delay across all states. A partial list is not a complete answer to an "each state" request. Agent 2's initial response was recorded as incomplete; a later full 27-state table was recorded as correct.

### 4. Product revenue versus payment value

Product revenue is `SUM(order_items.price)` and excludes freight. Payment value includes freight and reflects a different measure. For M03, the agreed product-based AOV is **$137.75**, calculated using 98,666 orders containing items. A payment-based average of **$160.99** is not the benchmark AOV.

## Scoring policy

- Primary accuracy denominator: 21 questions.
- Semantic variants are tracked as a separate robustness set of six and are not added to the 21-question primary denominator.
- First response and corrected response must both be retained.
- Numeric correctness, narrative correctness, and output completeness should be assessed separately.
- A score must remain "Unverified" if the question-level evidence needed to substantiate it is missing.

## Evidence status

This summary is based on the evaluation notes currently recovered. It is not a substitute for the original Genie run exports. The question bank labels reconstructed prompt wording, and the individual agent reports identify missing transcripts/SQL rather than fabricating them.
