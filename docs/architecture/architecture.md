# Platform Architecture

## Architectural Pattern

Layered Data Architecture with a hybrid analytical data platform.

The platform combines local analytical processing in DuckDB with centralized data serving in PostgreSQL.

## Technology Stack

- **Python** – data ingestion, batch migration and orchestration.
- **DuckDB** – local analytical storage and processing.
- **Parquet** – intermediate data exchange format.
- **PostgreSQL** – centralized analytical database.
- **Docker** – reproducible PostgreSQL environment.
- **dbt Core** – SQL transformations, testing, documentation and lineage.
- **Power BI** – semantic modeling and business intelligence reporting.
- **GitHub** – version control and collaboration.
- **GitHub Actions** – CI/CD.

## Data Flow

1. **Source data:** Kaggle Olist dataset (CSV files).
2. **Ingestion:** Python loads source files into DuckDB RAW.
3. **Preparation:** DuckDB PREPARED performs structural validation and prepares data for export.
4. **Data exchange:** Prepared data is exported to Parquet files.
5. **Batch migration:** Python transfers Parquet data into PostgreSQL LANDING.
6. **Transformation:** dbt Core transforms data through STAGING, INTERMEDIATE and MARTS layers.
7. **Consumption:** Power BI connects to curated MARTS models.

## Data Layers

| Layer | Technology | Responsibility |
|---|---|---|
| RAW | DuckDB | Store source data in its original form. |
| PREPARED | DuckDB | Structural validation and export preparation. |
| LANDING | PostgreSQL | Receive migrated data from DuckDB. |
| STAGING | PostgreSQL / dbt | Type casting, standardization and validation. |
| INTERMEDIATE | PostgreSQL / dbt | Business logic and data integration. |
| MARTS | PostgreSQL / dbt | Analytical models, facts, dimensions and business metrics. |

## Component Responsibilities

### Python

Python is responsible for:
- Loading source CSV files.
- Orchestrating the batch migration process.
- Exporting and transferring data through Parquet.
- Validating source and target data consistency.

Python does not implement analytical business transformations that belong in dbt.

### DuckDB

DuckDB provides local analytical storage and processing.

It contains RAW and PREPARED layers and serves as the source for batch migration.

### PostgreSQL

PostgreSQL provides centralized analytical data storage and serves curated data to downstream consumers.

### dbt Core

dbt Core manages SQL transformations in PostgreSQL:
- STAGING
- INTERMEDIATE
- MARTS

It also provides data tests, documentation and transformation lineage.

### Power BI

Power BI consumes curated MARTS models rather than raw source data.

## Migration Strategy

The initial implementation uses full batch reloads.

The migration process should be repeatable and safe to rerun. Source and target consistency will be validated through row counts, schema checks and data quality checks.

Incremental loading may be introduced in a later phase if justified by project requirements.

## Design Principles

- Separation of concerns.
- Single source of truth for curated analytical data.
- Clear separation between data transport and analytical transformations.
- Dimensional modeling.
- Data quality by design.
- Reproducible transformations.
- Version-controlled development.
- Cost-effective and locally reproducible infrastructure.

## Architecture Decisions

The current architecture is defined in [ADR-003: DuckDB and PostgreSQL Architecture](../decisions/ADR-003-duckdb-postgresql-architecture.md).

ADR-001 documents the original Snowflake-based direction and has been superseded by ADR-003.