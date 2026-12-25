# NovaMart Business KPI Definitions

These are the benchmark reference definitions. Genie answers should be assessed against these definitions rather than against a plausible but differently defined metric.

| KPI | Agreed definition | Reference |
|---|---|---:|
| Total orders | Count of order records | 99,441 |
| Unique customers | Distinct `customer_unique_id`, not `orders.customer_id` | 96,096 |
| Product catalogue | Distinct products | 32,951 |
| Sellers | Distinct sellers | 3,095 |
| Product revenue | `SUM(order_items.price)`; exclude freight | $13,591,643.70 |
| AOV | Product revenue divided by distinct orders containing order items (98,666) | $137.75 |
| Late delivery rate | Late delivered orders divided by eligible delivered orders | 8.11% |
| Repeat customers | Customers with at least two distinct orders | 2,997 (3.12%) |
| One-time customers | Customers with exactly one order | 93,099 (96.88%) |

## Critical interpretation rules

### Unique customers

Use `customer_unique_id` to identify a customer across orders. The `customer_id` field in the orders table represents an order-level customer record and produces 99,441 distinct IDs in this dataset. Using it as the unique-customer key incorrectly returns the total order count instead of 96,096 unique buyers.

### Product revenue and AOV

Product revenue is the sum of `order_items.price`. Do not add `freight_value` when reporting product revenue.

AOV for this benchmark is:

`$13,591,643.70 / 98,666 orders containing items = $137.75`

A payment-based average of $160.99 is not the agreed M03 AOV. Payment value includes freight and uses a different value definition/denominator.

### Delivery performance

Use the `delivery_performance` table. Eligible delivered orders have a non-null delivered date and estimated delivery date and are not marked Not Delivered. An order is late when the delivered date is later than the estimated delivery date using date-based comparison.

- Delivered eligible orders: 96,476
- Late delivered orders: 7,827
- On-time delivered orders: 88,649
- Late delivery rate: 7,827 / 96,476 = 8.11%

Using all 99,441 orders as the denominator gives 7.87%; that is a different denominator and is not the benchmark definition.

### Repeat customers

A repeat customer has at least two distinct orders. The benchmark population is 96,096 unique customers.

- Repeat customers: 2,997 (3.12%)
- One-time customers: 93,099 (96.88%)
- Orders placed by repeat customers: 6,342
- Average orders per repeat customer: approximately 2.1
- Maximum orders by a repeat customer: 17

### Other reference values

- Peak monthly order volume: November 2017, 7,544 orders.
- Top product-revenue categories:
  1. health_beauty — $1,258,681.34
  2. watches_gifts — $1,205,005.68
  3. bed_bath_table — $1,036,988.68
  4. sports_leisure — $988,048.97
  5. computers_accessories — $911,954.32
- Total revenue across those five categories: $5,400,679.00 (rounded to cents from the component values).
- Cancellations: 625 / 99,441 = 0.63%.
- Payment total: $16,008,872.12. This is not the product-revenue KPI.

## Common validation failures

- Counting `customer_id` instead of `customer_unique_id`.
- Including freight in product revenue or AOV.
- Dividing product revenue by all orders rather than the 98,666 orders containing items.
- Including undelivered orders in the delivered-order late-rate denominator.
- Joining one-to-many tables and inflating order/customer counts.
- Reporting a partial ranking or breakdown when the question requests the full result.
