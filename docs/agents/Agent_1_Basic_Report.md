# Databricks Genie Agent 1 – Basic Evaluation Report

## 1. Agent profile

- **Agent:** `NovaMart_DB_Agent_1_Basic`
- **Platform:** Databricks Genie
- **Configuration:** Basic / tables-only baseline
- **Resources:** Ten NovaMart tables
- **Metadata:** No curated table or column descriptions
- **Custom instructions:** None
- **Purpose:** Establish baseline Genie performance before adding business metadata or explicit KPI instructions.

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

## 3. Overall result

The recorded Agent 1 result was **19/21 = 90.48%**.

| Difficulty | Result | Notes |
|---|---:|---|
| Easy | 5/7 | E06 and another Easy item were recorded as incorrect in the summary; detailed transcript for the second item is not available here |
| Medium | 7/7 | All seven Medium questions recorded as correct |
| Hard | 6/7 | H02 was recorded as incorrect |
| **Overall** | **19/21 (90.48%)** | Two incorrect primary answers |

The question-level evidence recovered identifies E06 and H02 as failures associated with customer identity interpretation. The remaining Easy failure's exact ID and transcript are not present in the recovered record, so it is intentionally not guessed here. The section subtotal above should be reconciled against the original run tracker before treating the breakdown as final: 5 + 7 + 6 = 18, while the recorded total is 19.

## 4. Incorrect-answer analysis

### E06 – Unique-customer semantic variant

**Expected result:** 96,096 unique customers.

**Observed issue:** The agent used `customer_id` rather than `customer_unique_id` when identifying unique buyers. This produced 99,441, matching the order-level customer-record count rather than the benchmark's unique-customer count.

**Why it is incorrect:** The benchmark defines a customer across purchases using `customer_unique_id`. The `customer_id` value in the orders data does not consolidate repeat purchases into the same real-world customer identity. The result therefore overstates the unique customer base.

**Correct validation logic:** Count distinct `customer_unique_id` across the customer/order relationship at the correct grain. Expected = 96,096.

**Root cause classification:** Business-entity ambiguity / missing semantic definition.

### H02 – Repeat-customer percentage

**Expected result:** 2,997 repeat customers out of 96,096 unique customers = 3.12%.

**Observed issue:** The recorded failure was tied to the same customer-key ambiguity: counting order-level `customer_id` instead of grouping by `customer_unique_id`.

**Why it is incorrect:** Repeat-customer analysis requires grouping multiple orders belonging to the same customer. If each order-level customer ID is treated as a unique buyer, repeat behaviour cannot be identified correctly and the denominator is wrong.

**Correct validation logic:**
1. Group orders by `customer_unique_id`.
2. Count distinct orders per unique customer.
3. Classify customers with at least two orders as repeat customers.
4. Divide repeat customers by 96,096 unique customers.
5. Expected repeat-customer share = 3.12%.

**Root cause classification:** Grain mismatch and incorrect customer identifier.

## 5. Correct-answer evidence recovered

- E01 returned 99,441 total orders, matching the benchmark.
- M02 monthly product revenue was recorded as correct at the value level. The monthly calculation should use `SUM(order_items.price)` and exclude freight. The response included an inaccurate narrative claim about the 2018 monthly range, so numeric correctness and narrative accuracy should be assessed separately.
- H07, a repeat-customer semantic variant, was recorded as correct in the available summary. Preserve the response/SQL before using this as strong evidence of robustness.

## 6. Key learning

The tables-only agent could answer many questions accurately, but the customer identity issue shows why correct table selection is not enough. Business entities, grain, and KPI definitions matter. A field named `customer_id` may look appropriate while still representing a different level of identity than the business KPI requires.

## 7. Evidence limitations

This report uses the recorded 19/21 overall score and the recovered failure explanations. The complete 21-row response tracker and all SQL transcripts were not available in the retrieved history. The Easy subtotal conflicts arithmetically with the overall score and must be checked against the original tracker. No missing response or SQL has been invented.
