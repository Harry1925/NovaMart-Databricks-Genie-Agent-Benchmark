# NovaMart – Databricks Genie Agent 3 (Advanced) Evaluation Report

## 1. Agent Overview

**Agent Name:** `NovaMart_DB_Agent_3_Advanced`  
**Platform:** Databricks Genie  
**Project:** NovaMart – Cross-Platform AI Analytics & Text-to-SQL Benchmark  
**Evaluation Date:** 23 December 2026

Agent 3 was configured with detailed table and column metadata along with advanced custom instructions. The objective was to evaluate whether combining metadata with explicit business rules improves the accuracy, consistency, and reliability of AI-generated SQL and business analytics responses.

Unlike Agent 1, which used a basic configuration, and Agent 2, which included metadata, Agent 3 was designed to provide additional business context and analytical guidance.

## 2. Agent Configuration

| Configuration | Details |
|---|---|
| Agent Name | `NovaMart_DB_Agent_3_Advanced` |
| Warehouse | Serverless Starter Warehouse |
| Dataset | NovaMart |
| Tables Connected | 10 |
| Table Metadata | Enabled |
| Column Metadata | Enabled |
| Custom Instructions | Advanced business and analytical instructions |
| Example Questions | Not configured |
| Evaluation Questions | 21 primary questions |
| Semantic Variants | 6 additional questions |

## 3. Dataset Configuration

The agent was connected to the same ten NovaMart tables used in the previous two evaluations:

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

The same dataset and table structure were maintained to ensure a fair comparison across all three agents.

## 4. Advanced Instructions and Business Context

Agent 3 included additional instructions to help Genie understand the business meaning of the dataset and apply consistent analytical definitions.

The instructions focused on:

- Using `customer_unique_id` for identifying individual customers.
- Calculating product revenue using `order_items.price` and excluding freight charges.
- Calculating Average Order Value using product revenue divided by distinct orders containing items.
- Calculating late delivery percentages using delivered orders only.
- Identifying repeat customers based on customers placing at least two distinct orders.
- Applying appropriate aggregation levels when joining orders, payments, reviews, and order items.
- Avoiding double counting caused by one-to-many relationships.
- Using chronological calendar-month reporting for monthly analysis.
- Applying consistent denominators for cancellation and delivery percentages.
- Validating SQL calculations and business definitions before presenting results.

## 5. Benchmark Evaluation Structure

Agent 3 was evaluated using the same 21-question benchmark.

| Difficulty | Question Range | Number of Questions |
|---|---|---:|
| Easy | E01–E07 | 7 |
| Medium | M01–M07 | 7 |
| Hard | H01–H07 | 7 |
| **Total** | **E01–H07** | **21** |

Six additional semantic variations were used to evaluate whether the agent could understand differently worded versions of the original questions.

| Semantic Variant | Original Question | Evaluation Area |
|---|---|---|
| E06 | E02 | Unique customers |
| E07 | E05 | Total sellers |
| M06 | M01 | Monthly order volume |
| M07 | M04 | Top five categories by revenue |
| H06 | H01 | Average delivery delay by state |
| H07 | H02 | Repeat customer percentage |

## 6. Expected Business KPI Definitions

The same benchmark definitions were applied to Agent 3 to maintain consistency.

| KPI | Expected Definition |
|---|---|
| Total Orders | Distinct order count |
| Unique Customers | Distinct `customer_unique_id` |
| Total Products | Distinct `product_id` |
| Total Sellers | Distinct `seller_id` |
| Product Revenue | `SUM(order_items.price)` |
| Average Order Value | Product revenue / distinct orders containing items |
| Late Delivery Rate | Late delivered orders / total eligible delivered orders |
| Repeat Customer Rate | Repeat customers / unique customers |
| Monthly Order Volume | Distinct orders grouped by calendar month |
| Cancellation Rate | Cancelled orders / total orders for the month |

## 7. Benchmark Reference Values

The following values were used as reference results during the three-agent evaluation.

| KPI | Expected Result |
|---|---:|
| Total Orders | 99,441 |
| Unique Customers | 96,096 |
| Total Products | 32,951 |
| Total Sellers | 3,095 |
| Product Revenue | $13,591,643.70 |
| Average Order Value | $137.75 |
| Delivered Orders | 96,476 |
| Late Delivered Orders | 7,827 |
| Late Delivery Rate | 8.11% |
| Repeat Customers | 2,997 |
| Repeat Customer Rate | 3.12% |

## 8. Evaluation Scoring

The agent's responses were evaluated using three classifications:

- **Correct:** The answer matched the expected business definition and benchmark result.
- **Partial:** The answer was directionally correct but incomplete or contained minor issues.
- **Incorrect:** The answer used an incorrect calculation, definition, denominator, or result.

The accuracy calculation was:

`Accuracy = (Correct Answers / 21) × 100`

The six semantic variations were evaluated separately to assess the agent's ability to interpret alternative question wording.

**Agent 3 final benchmark score:** Pending verified evaluation results.

## 9. Token and Compute Usage Investigation

As part of the broader three-agent evaluation, Databricks billing records were inspected through the `system.billing.usage` table.

The investigation identified Genie usage records and DBU consumption, but the token-related fields returned NULL for the inspected `GENIE_MODE` records.

Therefore, exact token consumption could not be established from the available billing records.

DBU consumption and token consumption are different measurements and should not be treated as interchangeable.

Agent-level usage also requires mapping the relevant Genie agent IDs to their corresponding agent names before reporting individual consumption.

## 10. Key Evaluation Objectives

The advanced configuration was intended to test improvements in:

1. Understanding business definitions and KPI calculations.
2. Generating accurate SQL queries.
3. Selecting appropriate join conditions.
4. Avoiding duplicate counting in one-to-many relationships.
5. Correctly identifying unique and repeat customers.
6. Calculating revenue and AOV consistently.
7. Producing complete monthly and state-level breakdowns.
8. Understanding semantic variations of business questions.
9. Maintaining consistent results across different question formats.

## 11. Final Conclusion

Agent 3 represents the advanced configuration in the NovaMart Databricks Genie benchmark.

By combining table metadata, column metadata, and detailed business instructions, the configuration was designed to improve the agent's understanding of the dataset and reduce ambiguity in analytical queries.

The final performance comparison should be based on its verified benchmark responses, including correctness, completeness, semantic-variant accuracy, and consistency with the agreed business definitions.

The results will help determine whether adding detailed business context provides measurable improvements over the basic and metadata-only configurations.

**Note:** The final Agent 3 score and question-level findings must be inserted from the completed evaluation tracker before this report is treated as a final performance assessment.
