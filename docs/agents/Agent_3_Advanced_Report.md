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

## 4. Evaluation design

- Primary benchmark: 21 questions.
- Semantic variants: six.
- Difficulty groups: Easy, Medium, Hard.
- Variant mapping recorded in the report draft:
  - E06 → E02
  - E07 → E05
  - M06 → M01
  - M07 → M04
  - H06 → H01
  - H07 → H02

**Mapping caution:** Other benchmark records identify H06 and H07 as repeat-customer variants mapped to H02, with H06's full prompt explicitly requesting repeat and one-time customer counts, percentages, and average repeat orders. Use H06 → H02 as the validated mapping. The earlier H06 → H01 mapping in the draft is inconsistent and should not be used.

## 5. Expected KPI controls

Agent 3 should be assessed against the same reference definitions as Agents 1 and 2:

- Total orders: 99,441.
- Unique customers: 96,096 using `customer_unique_id`.
- Product revenue: $13,591,643.70 excluding freight.
- AOV: $137.75 using 98,666 orders containing items.
- Late delivery rate: 8.11% of 96,476 eligible delivered orders.
- Repeat customers: 2,997 / 96,096 = 3.12%.
- One-time customers: 93,099 / 96,096 = 96.88%.

## 6. Usage and token-measurement caveat

The billing review inspected `system.billing.usage` Genie usage records. For the inspected `GENIE_MODE` records, `token_count` and `token_type` were NULL. The recorded `usage_quantity` represents DBU consumption, not token count.

Therefore:
- Do not label DBUs as tokens.
- Do not estimate tokens from DBUs without a documented conversion.
- Map Genie agent IDs to agent display names before attributing usage to individual agents.
- Keep token usage marked unavailable when the billing source does not expose it.

## 7. Final score status

**Final question-level score: not verified in the available report record.**

The report draft documented the configuration and 21-question / six-variant evaluation design, but the final validated tracker and per-question outputs were not present in the retrieved record. No accuracy percentage or pass/fail count is invented here.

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

Agent 3 is the most instruction-rich configuration. The benchmark hypothesis is that explicit KPI definitions and join/grain rules should reduce semantic ambiguity. That hypothesis must be supported by the final question-level results; configuration richness alone does not establish higher accuracy.
