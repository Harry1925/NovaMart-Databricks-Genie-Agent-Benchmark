# Databricks Genie Agent 2 – Metadata Evaluation Report

## 1. Agent profile

- **Agent:** `NovaMart_DB_Agent_2_Metadata`
- **Platform:** Databricks Genie
- **Configuration:** Metadata-enabled
- **Warehouse:** Serverless Starter Warehouse
- **Resources:** Same ten NovaMart tables as Agent 1
- **Table descriptions:** Configured
- **Column descriptions:** Configured
- **Custom instructions:** None in the metadata-only configuration
- **Example questions:** None
- **Synonyms:** None recorded

The purpose of Agent 2 was to measure the effect of table and column descriptions without relying on a long custom-instruction block.

## 2. Metadata scope

Table and column descriptions were added to help Genie interpret business meaning and column roles. The delivery-performance table metadata specifically covered:

- `order_id`
- `purchase_date`
- `delivered_date`
- `estimated_delivery_date`
- `delivery_days`
- `delay_days`
- `delivery_status`

The same ten resources were used:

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

## 3. Final benchmark outcome

The final recorded evaluation was **21/21 = 100%** across the 21-question primary benchmark. The six semantic variants were also recorded as correct in the final evaluation summary.

This score represents the final validated state, including corrected/rerun answers where applicable. It should not be interpreted as proof that every first response was immediately complete and correct.

## 4. Important correction and completeness observations

### M05 – Late-delivery percentage

The first response was noted as having a denominator issue and was corrected on rerun. The benchmark denominator is eligible delivered orders, not all orders.

- Eligible delivered orders: 96,476
- Late delivered orders: 7,827
- Correct rate: 8.11%

A result of 7.87% uses all 99,441 orders as the denominator and does not match the agreed benchmark definition. The final score reflects the corrected interpretation; the initial response should remain in the audit trail.

### H01 – Average delivery delay by state

The first answer was described as partially correct because it ranked/interpreted state delay values but did not initially provide the complete state-level result. A later complete 27-state table was recorded as correct.

This is a completeness lesson: when the prompt requests each state, returning only selected states is not a fully complete answer even if the shown values are plausible.

### H02 – Repeat-customer percentage

The benchmark target is 2,997 repeat customers / 96,096 unique customers = 3.12%. Repeat customers must be identified by grouping on `customer_unique_id`, not by treating `customer_id` in the orders table as the unique buyer key.

## 5. Interpretation of the result

Agent 2's final 21/21 result indicates that curated table and column descriptions provided useful context for the tested benchmark. It is a meaningful improvement over the recorded Agent 1 result of 19/21, but the comparison must retain the rerun qualification for M05 and the completeness correction for H01.

Metadata can help clarify what a column represents, but it is not a substitute for explicit metric rules. The benchmark's AOV, customer identity, and delivery denominator definitions should remain in the KPI reference document.

## 6. Semantic variants

The final summary records all six variants as correct:

- E06 → E02 (unique customers)
- E07 → E05 (seller count)
- M06 → M01 (monthly order volume)
- M07 → M04 (top category revenue)
- H06 → H02 (repeat-customer breakdown)
- H07 → H02 (repeat-customer semantic rephrasing)

H06 specifically asks for repeat customers, one-time customers, each group's percentage of the customer base, and average orders per repeat customer. The benchmark references are 2,997 repeat customers (3.12%), 93,099 one-time customers (96.88%), and approximately 2.1 orders per repeat customer.

## 7. Evidence limitations

The retrieved prior-conversation records preserve the configuration, final score, and key correction notes, but not every individual Genie response and generated SQL statement. This report therefore does not fabricate a 21-row result table or quote SQL that is not present. Add exact screenshots, SQL, and first-response/corrected-response pairs to the relevant results folder when available.
