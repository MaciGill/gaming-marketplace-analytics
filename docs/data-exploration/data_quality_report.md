# Data Quality Assessment

## 1. Executive Summary

The Olist dataset was evaluated across the following areas:

- Data completeness
- Duplicate records
- Candidate primary keys
- Referential integrity
- Data granularity
- Geolocation consistency

The analysis identified several characteristics requiring controlled transformation.

No source records were deleted during exploration.

## 2. Primary Key Validation

| Table | Candidate Key | Result |
|---|---|---|
| customers | customer_id | PASS |
| orders | order_id | PASS |
| products | product_id | PASS |
| sellers | seller_id | PASS |
| order_items | order_id + order_item_id | PASS |
| payments | order_id + payment_sequential | PASS |
| reviews | review_id + order_id | PASS |
| category_translation | product_category_name | PASS |

Note: Candidate keys were validated for uniqueness and null values. Business-level uniqueness assumptions require further validation.

## 3. Duplicate Analysis

| Table | Duplicate Rows | Result |
|---|---:|---|
| customers | 0 | PASS |
| geolocation | 261,831 | INVESTIGATE |
| orders | 0 | PASS |
| order_items | 0 | PASS |
| payments | 0 | PASS |
| reviews | 0 | PASS |
| products | 0 | PASS |
| sellers | 0 | PASS |
| category_translation | 0 | PASS |

Geolocation contains approximately 26.18% identical records.

These records will be retained in RAW and handled in subsequent transformation layers.

## 4. Data Completeness

Important missing values:

| Table | Column | Missing Records |
|---|---|---:|
| reviews | review_comment_title | 87,656 |
| reviews | review_comment_message | 58,247 |
| orders | order_delivered_customer_date | 2,965 |
| orders | order_delivered_carrier_date | 1,783 |
| orders | order_approved_at | 160 |
| products | product_category_name | 610 |

Missing review comments are not automatically considered data quality failures.

Missing delivery timestamps require analysis against order status.

Product records with missing categories will be retained.

## 5. Referential Integrity

| Relationship | Orphan Records | Result |
|---|---:|---|
| orders → customers | 0 | PASS |
| order_items → products | 0 | PASS |
| order_items → sellers | 0 | PASS |

## 6. Geolocation Assessment

Original records: 1,000,163.

Identified full-row duplicates: 261,831.

Unique geographical locations after aggregation: 19,615.

Location grain:

ZIP_CODE_PREFIX + NORMALIZED_CITY + STATE.

Additional observations:

- 8,556 ZIP prefixes are associated with multiple cities.
- 8 ZIP prefixes are associated with multiple states.
- City names require normalization.
- ZIP prefixes must be stored as strings.

Recommended transformation:

Aggregate geographical observations using the average latitude and longitude for each location key.

Original records must remain available in RAW.

## 7. Recommended Actions

1. Preserve original source data.
2. Implement data type standardization.
3. Implement primary key tests.
4. Implement foreign key tests.
5. Investigate missing delivery timestamps.
6. Normalize geographical names.
7. Build an aggregated geographical dimension.
8. Implement automated data quality tests in dbt.

## 8. Conclusion

The dataset is suitable for building an analytical data platform.

The identified issues are manageable through controlled transformations and documented business rules.

Further validation will be implemented in the Snowflake and dbt layers.