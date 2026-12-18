# Gaming Marketplace Analytics Platform

An end-to-end analytics platform simulating a modern gaming marketplace, built with Snowflake, dbt, SQL, Python and Power BI.

The project demonstrates the design and implementation of a modern analytical data platform, covering data ingestion, transformation, dimensional modeling, data quality, semantic modeling and business intelligence reporting.

## Business Context

The platform simulates an online marketplace where customers purchase digital products through multiple sellers.

The analytical solution focuses on five business domains:

- Revenue Analytics
- Customer Intelligence
- Product Performance
- Marketplace Performance
- Customer Experience

The project uses the Brazilian E-Commerce Public Dataset by Olist as its source data.

**Data source:** [Brazilian E-Commerce Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data ingestion and validation |
| Snowflake | Cloud Data Warehouse |
| SQL | Data transformation |
| dbt Core | Analytics Engineering |
| Power BI | Semantic modeling and reporting |
| DAX | Business calculations |
| Git / GitHub | Version control |
| GitHub Actions | CI/CD |
| pytest | Python testing |

## Architecture

The platform follows a layered data architecture:

```text
Kaggle Dataset
      |
      v
Python Ingestion
      |
      v
Snowflake RAW
      |
      v
dbt STAGING
      |
      v
dbt INTERMEDIATE
      |
      v
dbt MARTS
      |
      v
Power BI Semantic Model
      |
      v
Power BI Reports
```

## Data Modeling

The analytical layer will follow dimensional modeling principles and use a Star Schema.

Planned fact tables:

- FCT_ORDERS
- FCT_ORDER_ITEMS
- FCT_PAYMENTS
- FCT_REVIEWS

Planned dimensions:

- DIM_CUSTOMERS
- DIM_PRODUCTS
- DIM_SELLERS
- DIM_DATE

## Business KPIs

The analytical solution will cover:

- Total Revenue
- Average Order Value
- Revenue Growth
- Customer Lifetime Value
- Repeat Purchase Rate
- Customer Retention
- RFM Segmentation
- Product Performance
- Seller Performance
- Delivery Performance

## Project Structure

```text
gaming-marketplace-analytics/
│
├── .github/
├── data/
├── ingestion/
├── snowflake/
├── dbt_gaming/
├── powerbi/
├── docs/
├── tests/
├── README.md
└── requirements.txt
```

## Development Approach

The project is developed incrementally using:

- Feature-based Git branching
- Pull Requests
- Code Reviews
- Automated Testing
- Architecture Decision Records
- Technical Documentation

## Project Status

Currently in development.

| Phase | Status |
|---|---|
| Project Foundation | In Progress |
| Data Exploration | Planned |
| Snowflake Infrastructure | Planned |
| Data Ingestion | Planned |
| dbt Transformations | Planned |
| Data Quality | Planned |
| Advanced SQL | Planned |
| Power BI Semantic Model | Planned |
| Advanced DAX | Planned |
| Power BI Reports | Planned |
| CI/CD | Planned |

## Disclaimer

This is a portfolio project based on publicly available Olist e-commerce data.

The gaming marketplace context is a business simulation. The source dataset does not contain actual gaming activity, gameplay events or player engagement metrics.