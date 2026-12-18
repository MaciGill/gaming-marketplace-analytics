# Data Inventory

## 1. Source

Brazilian E-Commerce Public Dataset by Olist.

Source: Kaggle – Brazilian E-Commerce Dataset.

The dataset contains information about customers, orders, products, sellers, payments, reviews and geographical locations.

## 2. Dataset Overview

| Table | Rows | Columns |
|---|---:|---:|
| customers | 99,441 | 5 |
| geolocation | 1,000,163 | 5 |
| orders | 99,441 | 8 |
| order_items | 112,650 | 7 |
| order_payments | 103,886 | 5 |
| order_reviews | 99,224 | 7 |
| products | 32,951 | 9 |
| sellers | 3,095 | 4 |
| category_translation | 71 | 2 |

Total source records: 1,649,022.

## 3. Grain and Candidate Keys

| Table | Grain | Candidate Key |
|---|---|---|
| customers | One row per customer_id | customer_id |
| orders | One row per order_id | order_id |
| order_items | One row per order item | order_id + order_item_id |
| payments | One row per payment | order_id + payment_sequential |
| reviews | One row per review record | review_id + order_id |
| products | One row per product_id | product_id |
| sellers | One row per seller_id | seller_id |
| geolocation | One row per geographical observation | No unique source key identified |
| category_translation | One row per category | product_category_name |

## 4. Important Observations

- Orders and order_items have different levels of granularity.
- One order can contain multiple order items.
- One order can have multiple payment records.
- Review ID is not unique in the source dataset.
- Geolocation contains multiple observations for the same geographical area.
- ZIP code prefixes should be treated as strings, not numeric identifiers.

## 5. Geolocation Aggregation

The original geolocation dataset contains 1,000,163 records.

After grouping by:

- ZIP code prefix
- Normalized city
- State

we obtained 19,615 unique geographical locations.

No duplicate combinations were identified after aggregation.

## 6. Source Limitations

The dataset represents traditional e-commerce activity.

It does not contain actual gaming activity, gameplay events, player sessions or in-game transactions.

The gaming marketplace business context is a simulation built on top of the Olist dataset.