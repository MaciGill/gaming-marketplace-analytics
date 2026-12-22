# ADR-003: DuckDB and PostgreSQL Architecture

- **Status:** Accepted
- **Date:** 2026-12-22
- **Decision makers:** Project owner
- **Supersedes:** Previous Snowflake-based infrastructure direction

## 1. Context

The project requires an analytical data platform capable of ingesting, transforming, validating, and serving the Brazilian E-Commerce Public Dataset by Olist.

The initial infrastructure direction considered Snowflake as the cloud data warehouse. However, after evaluating the project's scope, technical requirements, and infrastructure costs, the Snowflake-based approach was reconsidered.

The infrastructure cost associated with Snowflake would be too high relative to the project's scale, expected workload, and portfolio-oriented objectives. Maintaining a cloud data warehouse would introduce ongoing consumption-based costs without providing sufficient benefits for this particular use case.

The project also aims to demonstrate practical data engineering skills, including SQL transformations, analytical modeling, data quality, database administration, orchestration, and integration with BI tools.

A lightweight, reproducible, and cost-effective architecture is therefore preferred.

## 2. Decision

The project will use a hybrid architecture based on DuckDB and PostgreSQL.

The selected technology stack is:

| Technology | Responsibility |
|---|---|
| DuckDB | Local analytical processing and data preparation |
| PostgreSQL | Target relational database and analytical serving layer |
| dbt Core | SQL transformations, dependency management, testing, and documentation |
| Python | Data ingestion, batch migration, and process orchestration |
| Parquet | Intermediate columnar data exchange format |
| Docker | Reproducible PostgreSQL environment |
| Power BI | Business intelligence and reporting |

PostgreSQL will run in Docker, while DuckDB will operate locally.

The project will use a single dbt Core project with the PostgreSQL adapter (`dbt-postgres`).

The architecture separates data preparation, data transport, analytical transformation, and data consumption.

## 3. Architecture and Data Flow

The planned data flow is:

```text
OLIST CSV DATASET
       |
       v
     DUCKDB
       |
       +-- RAW
       |    Original source records
       |
       +-- PREPARED
            Data preparation
            Basic validation
            Export preparation
       |
       v
  PARQUET EXPORT
       |
       v
  PYTHON BATCH MIGRATION
       |
       v
  POSTGRESQL
       |
       +-- LANDING
       |    Imported datasets
       |
       +-- STAGING (dbt)
       |    Type casting
       |    Standardization
       |    Data validation
       |
       +-- INTERMEDIATE (dbt)
       |    Business logic
       |    Data integration
       |
       +-- MARTS (dbt)
            Fact tables
            Dimension tables
            Business metrics
       |
       v
     POWER BI
```

### 3.1 DuckDB

DuckDB will be responsible for:

- Loading the original Olist CSV files.
- Maintaining a local analytical database.
- Preserving source data in the RAW layer.
- Performing initial data inspection and preparation.
- Applying basic ingestion and structural validation.
- Preparing datasets for downstream processing.
- Exporting prepared datasets to Parquet.

Raw source data must remain unchanged. Transformations must not overwrite original source records.

The PREPARED layer will contain datasets ready for batch migration. It will not duplicate the analytical transformation logic implemented in dbt.

### 3.2 Python and Batch Migration

Python will orchestrate the transfer of prepared datasets from DuckDB to PostgreSQL.

The migration process will:

- Read prepared datasets from DuckDB.
- Export datasets to Parquet.
- Load Parquet data into PostgreSQL LANDING tables.
- Validate source and target data.
- Record migration execution results.
- Handle failures and support safe reruns.

The initial implementation will use full batch reloads rather than incremental loading.

Migration processes should be repeatable and designed to avoid inconsistent target data after failed executions.

The migration process should validate:

- Source and target row counts.
- Column definitions and data types.
- Null values.
- Key uniqueness.
- Referential integrity.

Incremental loading may be introduced in a later development phase if justified by project requirements.

### 3.3 PostgreSQL

PostgreSQL will serve as the target database for analytical workloads.

It will contain:

- LANDING tables populated through batch migration.
- STAGING models managed by dbt.
- INTERMEDIATE models implementing business logic.
- MARTS containing analytical fact and dimension tables.

The analytical model will follow a dimensional modeling approach, primarily using a Star Schema.

PostgreSQL will also provide the database interface for downstream reporting and analytical tools.

### 3.4 dbt Core

dbt Core will manage transformations within PostgreSQL.

It will provide:

- SQL-based transformation models.
- Explicit model dependencies.
- Data quality tests.
- Documentation.
- Data lineage.

The project will use a single dbt Core project with the PostgreSQL adapter (`dbt-postgres`).

The dbt project will be organized into three logical model layers:

- **STAGING:** source standardization, type conversion, and initial validation.
- **INTERMEDIATE:** business logic, joins, and integration of datasets.
- **MARTS:** business-facing facts, dimensions, and metrics.

dbt will own analytical transformation logic. Python will be responsible for ingestion and data transport, avoiding unnecessary duplication of transformation responsibilities.

### 3.5 Power BI

Power BI will consume the analytical models exposed by PostgreSQL.

It will be responsible for:

- Connecting to PostgreSQL.
- Building the semantic model.
- Defining business measures using DAX.
- Delivering interactive reports and dashboards.

The reporting layer should use the curated MARTS models rather than depending directly on raw source datasets.

## 4. Alternatives Considered

### 4.1 Snowflake

**Rejected.**

Snowflake provides a scalable cloud data warehouse with advanced enterprise capabilities. However, its consumption-based pricing introduces infrastructure costs that are disproportionate to this project's scale and portfolio objectives.

The expected benefits do not justify the additional cost and operational complexity.

### 4.2 PostgreSQL Only

**Rejected.**

PostgreSQL could handle the complete data pipeline, including ingestion and analytical transformations.

However, using DuckDB alongside PostgreSQL provides an opportunity to demonstrate two complementary database technologies:

- DuckDB for local analytical processing.
- PostgreSQL for relational data serving and analytical modeling.

This separation also provides a practical opportunity to demonstrate batch data migration.

### 4.3 DuckDB Only

**Rejected.**

DuckDB is well suited to local analytical processing, but PostgreSQL provides a more representative target environment for database integration, concurrent access, BI connectivity, and relational database administration.

Separating processing from serving makes the architecture more explicit and provides experience with two complementary database systems.

## 5. Consequences

### Positive consequences

- No ongoing Snowflake infrastructure consumption costs.
- Lower infrastructure costs and complexity.
- Reproducible local development environment.
- Practical experience with DuckDB and PostgreSQL.
- Demonstration of batch data migration.
- Clear separation between data preparation, transport, transformation, and analytical serving.
- Integration of dbt Core into the transformation workflow.
- Compatibility with Power BI and Python-based analytics.
- Opportunity to demonstrate SQL engineering, database modeling, testing, and data pipeline design.

### Negative consequences and limitations

- The architecture does not provide the managed scalability of a cloud data warehouse.
- Batch migration introduces an additional processing step.
- PostgreSQL infrastructure and Docker environment require local maintenance.
- The solution is not designed for real-time data ingestion.
- Local resource availability may limit processing performance for larger datasets.
- Additional engineering effort is required to maintain the migration process and validate consistency between systems.

These limitations are acceptable given the project's scope and objectives.

## 6. Implementation Plan

The implementation will be divided into the following phases:

1. Set up DuckDB and establish the RAW and PREPARED layers.
2. Implement CSV ingestion and basic data quality validation.
3. Prepare Parquet exports from DuckDB.
4. Configure PostgreSQL using Docker.
5. Create PostgreSQL LANDING schemas and tables.
6. Implement repeatable batch migration from DuckDB to PostgreSQL.
7. Configure dbt Core with the PostgreSQL adapter.
8. Develop STAGING, INTERMEDIATE, and MARTS models.
9. Implement automated data quality tests and documentation.
10. Integrate the resulting analytical model with Power BI.

## 7. Final Decision

The project adopts DuckDB and PostgreSQL as the core database technologies, with dbt Core managing analytical transformations in PostgreSQL.

Python will orchestrate ingestion and batch migration, while Parquet will serve as the intermediate data exchange format.

This architecture offers an appropriate balance between infrastructure cost, technical complexity, learning objectives, and analytical capabilities.

It is designed to demonstrate practical data engineering and analytics skills without introducing unnecessary cloud infrastructure expenses.