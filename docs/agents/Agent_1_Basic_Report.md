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

| Difficulty | Result | Recorded finding |
|---|---:|---|
| Easy | 6/7 | E06 was incorrect |
| Medium | 7/7 | All seven Medium prompts were recorded as correct |
| Hard | 6/7 | H02 was incorrect |
| **Overall** | **19/21 (90.48%)** | Two recorded failures |

The section totals reconcile with the overall score: 6 + 7 + 6 = 19. The exact response transcript and SQL for every successful question were not preserved in the recovered evaluation notes; this report does not invent them.

## 4. Incorrect-answer analysis

### E06 – Unique-customer semantic variant (maps to E02)

**Expected result:** 96,096 unique customers.

**Observed issue:** The agent used `customer_id` rather than `customer_unique_id` when identifying unique buyers. It returned 99,441, which is the order-level customer-record count in this dataset, not the benchmark's unique-customer count.

**Why it is incorrect:** The benchmark treats a person who places multiple orders as one customer. `customer_unique_id` is the key that consolidates a customer's activity across orders. Counting distinct `customer_id` values from the orders table does not perform that consolidation and returns 99,441.

**Correct validation logic:**
1. Identify the customer identity using `customer_unique_id`.
2. Count distinct customer identities at customer grain.
3. Avoid counting order rows or order-level customer IDs as people.
4. Expected result: **96,096**.

**Root-cause classification:** Business-entity ambiguity and incorrect identifier/grain.

### H02 – Repeat-customer percentage

**Expected result:** 2,997 repeat customers out of 96,096 unique customers = **3.12%**.

**Observed issue:** The recorded failure was associated with the same customer-key ambiguity: treating `customer_id` in the orders table as the unique-buyer key instead of grouping customer activity using `customer_unique_id`.

**Why it is incorrect:** Repeat-customer analysis depends on identifying the same person across multiple orders. If order-level customer records are treated as separate people, the agent cannot reliably identify repeat purchasing and the denominator is not the agreed customer base.

**Correct validation logic:**
1. Group order history by `customer_unique_id`.
2. Count distinct orders per unique customer.
3. Classify a customer as repeat when the customer has at least two distinct orders.
4. Divide repeat customers by all 96,096 unique customers.
5. Expected result: **2,997 / 96,096 = 3.12%**.

**Root-cause classification:** Grain mismatch, incorrect customer identifier, and failure to apply the repeat-customer business definition.

## 5. Other recorded observations

- **E01:** Returned 99,441 total orders, matching the benchmark.
- **M02:** Monthly product-revenue analysis was recorded as correct at the numeric level. The correct measure is `SUM(order_items.price)`, excluding freight. The response also contained an inaccurate narrative claim about the 2018 monthly range; numeric correctness and narrative accuracy must therefore be evaluated separately.
- **H07:** A repeat-customer semantic variant was recorded as correct in an earlier summary. Preserve its original response and SQL before treating it as strong evidence of semantic robustness.

## 6. What this baseline demonstrates

The tables-only agent answered most benchmark prompts accurately, but the customer-identity failures show that schema access alone does not guarantee correct business interpretation. A column can look suitable by name while representing a different entity grain. Unique buyers and repeat buyers require the correct cross-order identity key and explicit business logic.

## 7. Evidence limitations

The recovered record supports the overall score, section breakdown, E06/H02 failure explanations, and selected observations above. Complete Genie response transcripts and generated SQL for all 21 prompts were not present in the retrieved evaluation history. Exact missing outputs are intentionally not fabricated. Attach the original Genie screenshots, SQL, and tracker rows as they are recovered.
