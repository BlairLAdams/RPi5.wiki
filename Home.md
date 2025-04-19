# Raspberry Pi 5 Bare-Metal Analytics Platform

This project is a low-cost, bare-metal analytics experiment developed on a Raspberry Pi 5 using a minimal, headless Raspberry Pi OS Lite image. Inspired by the spirit of Maker Faire, the platform is designed for exploratory learning, rapid iteration, and modular development in the field of data engineering and analytics. It leverages Python, Bash, and Git to automate setup, enforce version control, and enable repeatable infrastructure-as-code practices.

The project emphasizes prompt engineering and generative AI (GenAI) tools to enhance productivity, particularly in the context of quality assurance, orchestration, and metadata-driven development. Each software component is introduced deliberately to support a lightweight, transparent, and modular data analytics environment, suitable for individual researchers, educators, and makers.

## Stack Overview

- **PostgreSQL**: Serves as the system's primary OLTP database, acting as both the data ingestion layer and a backend for analytical modeling. Raw datasets are ingested and stored in normalized form within bronze tables.

- **dbt (Data Build Tool)**: Enables SQL-based transformation of raw data into structured, analytical models using a medallion architecture. It is used to materialize silver (modeled) tables within PostgreSQL from raw bronze sources.

- **Dagster**: Provides orchestration and scheduling of data pipelines. It coordinates ETL steps, triggers dbt models, and ensures consistent pipeline execution across system restarts.

- **Metabase**: A user-friendly, open-source analytics and dashboarding tool connected to the PostgreSQL silver layer. It allows end-users to build charts and dashboards on curated data models without writing code.

- **Grafana**: Used for monitoring system health and resource usage, particularly through metrics exposed by Node Exporter and Prometheus.

- **Prometheus**: Collects and stores time-series data related to system metrics. It supports alerting, introspection, and real-time observability of the underlying hardware and services.

- **Node Exporter**: Gathers and exposes hardware-level and OS metrics from the Raspberry Pi for Prometheus ingestion.

## Architectural Approach

This platform follows a **medallion architecture**, a layered pattern commonly used in modern data engineering to organize datasets by their level of transformation:

- **Bronze Layer**: Raw data ingested directly from source files or APIs into PostgreSQL. Minimal validation or enrichment is applied at this stage to preserve original fidelity.
  
- **Silver Layer**: Transformed and cleaned data models created using dbt. These tables are structured to support analytics use cases and often represent enriched business logic or standardized schemas.

- **(Future Gold Layer)**: Not implemented in this iteration, but would include aggregated summaries, metrics, or high-value analytics products ready for end-user consumption.

## Schema Design

The platform distinguishes between **OLTP** and **OLAP** schemas within the same PostgreSQL instance:

- **OLTP (Online Transaction Processing)**: Supports row-level inserts and transactional workloads (e.g., data logging, ingestion, API writes). This includes all bronze-layer tables.

- **OLAP (Online Analytical Processing)**: Supports read-optimized, columnar-style analytical queries. The silver layer is structured for join efficiency, descriptive statistics, and dashboard responsiveness.

This separation of concerns ensures the platform remains performant, traceable, and maintainable, even under resource-constrained hardware.

## Intended Use

This project is an educational and experimental framework for data engineers, civic technologists, and systems tinkerers interested in low-cost, on-premise analytics. Its modular design encourages hands-on learning with database modeling, orchestration, metrics visualization, and GenAI-supported development workflows—all on a $35–$60 compute platform.
