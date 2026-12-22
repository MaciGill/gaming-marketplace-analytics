# ADR-001: Data Platform Architecture

## Status
Superseded

## Superseded by
ADR-003: DuckDB and PostgreSQL Architecture

## Context

The project aims to simulate a modern analytics
platform for a gaming marketplace.

The platform must support:
- Data ingestion
- Data transformation
- Analytical modeling
- Business intelligence reporting
- Data quality validation

## Decision

We will implement a layered data architecture
using:

- Python for data ingestion
- Snowflake as cloud data warehouse
- dbt for SQL transformations
- Power BI for semantic modeling and reporting
- GitHub for version control
- GitHub Actions for CI/CD

## Architecture

Raw -> Staging -> Intermediate -> Marts -> Power BI

## Consequences

Positive:
- Separation of responsibilities
- Reusable SQL transformations
- Centralized data warehouse
- Scalable analytical architecture
- Version-controlled development

Negative:
- Additional infrastructure complexity
- Snowflake operational costs
- More components to maintain