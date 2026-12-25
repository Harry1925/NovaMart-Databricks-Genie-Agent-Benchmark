# Databricks Genie Agent 3 – Advanced Evaluation Report

## 1. Agent profile

- **Agent:** `NovaMart_DB_Agent_3_Advanced`
- **Platform:** Databricks Genie
- **Project:** NovaMart – Cross-Platform AI Analytics & Text-to-SQL Benchmark
- **Evaluation date in report draft:** 23 December 2026
- **Warehouse:** Serverless Starter Warehouse
- **Dataset:** NovaMart
- **Resources:** Ten benchmark tables
- **Table metadata:** Enabled
- **Column metadata:** Enabled
- **Custom instructions:** Advanced business and metric instructions
- **Example questions:** None recorded

## 2. Tables

1. `category_translation`
2. `customers`
3. `delivery_performance`
4. `geolocation`
5. `order_items`
6. `order_payments`
7. `order_reviews`
8. `orders`
9. `products`
10. `sellers`

## 3. Advanced instruction themes

The custom instructions were designed to reduce ambiguity and enforce consistent business logic:

- Use `customer_unique_id` for unique-customer and repeat-customer analysis.
- Define product revenue as `SUM(order_items.price)`, excluding freight.
- Define AOV as product revenue divided by distinct orders containing items.
- Calculate late-delivery percentage using eligible delivered orders as the denominator.
- Define repeat customers as customers with at least two distinct orders.
- Avoid double-counting caused by one-to-many joins.
- Use calendar-month grouping for monthly trends.
- Keep cancellation and delivery denominators consistent and explicit.
- Validate calculations and SQL logic before presenting results.
- Do not assume columns that are not available in the selected resources.

These instructions encode the benchmark's business semantics rather than merely describing the schema.

## 4. Evaluation design and semantic mapping

The tracked benchmark uses the E01–E07, M01–M07, and H01–H07 identifiers: **21 tracked prompts**, including six semantic variants mapped to their base questions. The six variants test robustness to rephrasing; they are not six new KPI definitions.

| Variant | Base question | Test |
|---|---|---|
| E06 | E02 | Unique-customer counting |
| E07 | E05 | Seller counting |
| M06 | M01 | Monthly order-volume interpretation |
| M07 | M04 | Top category revenue ranking |
| H06 | H02 | Repeat vs one-time customer segmentation and average repeat orders |
| H07 | H02 | Repeat-customer KPI robustness under rephrasing |

**Mapping correction:** An earlier draft mapped H06 to H01. That was inconsistent with the preserved H06 prompt, which explicitly asks for repeat and one-time customer counts, percentages, and average orders per repeat customer. The correct mapping is **H06 → H02**.

## 5. Expected KPI controls

Agent 3 should be assessed against the same reference definitions as Agents 1 and 2:

- Total orders: **99,441**.
- Unique customers: **96,096** using `customer_unique_id`.
- Product revenue: **$13,591,643.70**, excluding freight.
- AOV: **$137.75**, using 98,666 orders containing items.
- Late delivery rate: **8.11%** of 96,476 eligible delivered orders.
- Repeat customers: **2,997 / 96,096 = 3.12%**.
- One-time customers: **93,099 / 96,096 = 96.88%**.
- Average orders per repeat customer: approximately **2.1**.

## 6. Usage and token-measurement caveat

The billing review inspected `system.billing.usage` Genie usage records. For the inspected `GENIE_MODE` records, `token_count` and `token_type` were NULL. The recorded `usage_quantity` represents DBU consumption, not token count.

Therefore:
- Do not label DBUs as tokens.
- Do not estimate tokens from DBUs without a documented conversion.
- Map Genie agent IDs to agent display names before attributing usage to individual agents.
- Keep token usage marked unavailable when the billing source does not expose it.

## 7. Final score status

**Final question-level score: not verified in the available report record.**

The recovered report material documents the configuration, instruction themes, benchmark design, and expected KPI controls, but does not include the final validated tracker or complete per-question outputs. No accuracy percentage or pass/fail count is invented here.

## 8. Required evidence to finalize

For each question, attach:
- Exact prompt as entered into Genie.
- Full answer.
- Generated SQL, if available.
- Expected benchmark value.
- Actual value and comparison.
- Pass/fail or partial classification.
- Any rerun/correction and the reason.
- Screenshot or export identifying the agent and run.

## 9. Interpretation

Agent 3 is the most instruction-rich configuration. The benchmark hypothesis is that explicit KPI definitions and join/grain rules should reduce semantic ambiguity. Configuration richness alone does not establish higher accuracy; the final question-level results must support any claim that Agent 3 outperformed the other configurations.
