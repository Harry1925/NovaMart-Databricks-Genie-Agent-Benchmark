# Failure Analysis and Validation Rules

## Why an answer can look plausible but still be wrong

A business answer should be evaluated against the requested entity, metric definition, row grain, filter scope, and denominator—not just whether its number looks reasonable.

## Failure categories

| Category | What goes wrong | NovaMart example | Validation approach |
|---|---|---|---|
| Wrong business key | Similar-looking IDs represent different entities | `customer_id` used instead of `customer_unique_id` | Verify entity definition and distinct key |
| Grain mismatch | Rows are counted at order, item, payment, or customer grain incorrectly | Counting order-level customer records as people | State expected grain before counting |
| Join multiplication | One-to-many joins duplicate rows and inflate sums/counts | Joining order items and payments without pre-aggregation | Inspect join cardinality and aggregate at correct grain |
| Wrong revenue measure | A related financial field is substituted | Payment value used as product revenue | Use `SUM(order_items.price)` for product revenue |
| Freight contamination | Freight is included in product-only revenue | Adding `freight_value` to product revenue | Exclude freight for the agreed product KPI |
| Wrong AOV denominator | Revenue is divided by a different order population | Dividing by all orders instead of orders containing items | Use 98,666 item-bearing orders |
| Wrong delivery denominator | Undelivered orders included in delivered-order rate | 7,827 / 99,441 = 7.87% | Use 96,476 eligible delivered orders |
| Incomplete result | Required categories, states, or periods are omitted | Partial state list for an "each state" question | Check requested output coverage |
| Date/trend error | Calendar grouping or incomplete periods are misinterpreted | Treating partial 2018 periods as complete months | Validate date range and data completeness |
| Narrative mismatch | Explanation contradicts the numeric result | Correct monthly values but inaccurate summary statement | Score numbers and narrative separately |

## Benchmark-specific validation controls

### Customer identity

- Unique customer count: 96,096 using `customer_unique_id`.
- Repeat customer: at least two distinct orders per `customer_unique_id`.
- Repeat customers: 2,997 (3.12%).
- One-time customers: 93,099 (96.88%).

### Product revenue and AOV

- Product revenue: `SUM(order_items.price)` = $13,591,643.70.
- Freight is excluded.
- AOV denominator: 98,666 distinct orders containing items.
- AOV: $137.75.
- Payment-based average $160.99 is not the agreed M03 product AOV.

### Delivery

- Eligible delivered orders: 96,476.
- Late delivered orders: 7,827.
- On-time delivered orders: 88,649.
- Late delivery rate: 8.11%.
- All-order denominator produces 7.87%, which is not the agreed delivered-order KPI.

### Completeness

If a question asks for every state, each month, a top 10 list, or both customer segments, check the complete requested output. Correct values for only part of the requested result should not receive an unqualified pass.

## First response versus corrected response

Never overwrite the first response in the audit trail. Record:
1. Initial prompt and response.
2. Initial SQL if available.
3. Error or omission identified.
4. Rerun prompt, if changed.
5. Corrected response and SQL.
6. Whether the final score uses first-response or corrected-response performance.

This distinction is especially important for Agent 2's M05 denominator correction and H01 completeness correction.
