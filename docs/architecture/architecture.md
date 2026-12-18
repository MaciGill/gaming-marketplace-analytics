# Platform Architecture

## Architectural Pattern

Layered Data Architecture.

## Data Flow

1. Source data: Kaggle Olist dataset.
2. Ingestion: Python.
3. Storage: Snowflake RAW.
4. Transformation: dbt.
5. Analytics: Snowflake MARTS.
6. Consumption: Power BI.

## Design Principles

- Separation of concerns.
- Single source of truth.
- Dimensional modeling.
- Data quality by design.
- Version-controlled development.
- Reproducible transformations.