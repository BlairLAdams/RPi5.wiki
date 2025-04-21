# Raspberry Pi 5 Open Source Analytics Platform

This project is a low-cost, modular analytics platform developed on a Raspberry Pi 5 running Raspberry Pi OS Lite in a headless configuration. It is inspired by the spirit of Maker Faire and intended as a learning-oriented, fully open-source experiment in hands-on data engineering. The system design emphasizes simplicity, observability, and reproducibility, while promoting best practices in infrastructure automation and modern data stack tooling.

## Purpose and Philosophy

The project demonstrates how a complete analytics stack can be constructed using open-source software and infrastructure-as-code (IaC) principles for approximately $200 in total hardware cost. By combining lightweight services, declarative setup scripts and Python, the platform allows researchers, educators, and technologists to iterate quickly, deploy repeatably, and learn actively in constrained environments.

It leverages generative AI (GenAI) tools to accelerate development and emphasizes prompt engineering and quality assurance testing as key capabilities for modern data workflows.

## Core Software Stack

- **PostgreSQL**: Relational database engine serving as the system's OLTP backend. Used to persist raw and transformed data across schema layers.
  
- **dbt (Data Build Tool)**: SQL-based transformation engine that materializes the silver analytical layer from bronze raw tables. Supports testing, documentation, and lineage tracking.

- **Dagster**: A Python-native orchestration framework that defines, schedules, and monitors ETL pipelines. Coordinates dbt jobs and ensures reproducible data workflows.

- **Metabase**: Web-based visualization and dashboarding tool that connects to the PostgreSQL silver schema. Allows end-users to explore data without writing code.

- **Grafana**: Metrics dashboarding tool used to visualize system health and performance statistics.

- **Prometheus**: Time-series data engine that scrapes system metrics from the Pi and services for monitoring and alerting.

- **Node Exporter**: Exposes Linux system metrics (CPU, memory, disk, network) to Prometheus via HTTP.

## Development Environment

- **Git**: All scripts, configuration files, and project assets are tracked using Git. The repository is limited to the `~/scr` directory on the Raspberry Pi to maintain clean system separation and simplify versioning and recovery.

- **Visual Studio Code (VS Code)**: Used as the client-side integrated development environment (IDE). Developers interact with the Raspberry Pi over SSH using VS Code’s Remote Development extension, enabling script authoring, configuration editing, and live system debugging from a laptop or desktop.

## Architectural Pattern: Medallion Layering

The system follows a **medallion architecture**:

- **Bronze Layer**: Raw ingested data, often as-is from files or APIs. Stored in normalized form for traceability and auditability.
- **Silver Layer**: Cleaned, joined, and validated data models. Suitable for reporting and exploration. Created using dbt.
- *(Optional Gold Layer)*: High-value aggregated views or business-critical dashboards (not implemented in the current version).

## Schema Design: OLTP and OLAP

- **OLTP (Online Transaction Processing)**: Fast, write-optimized PostgreSQL tables supporting ingestion and logging. Represented by the bronze schema.
- **OLAP (Online Analytical Processing)**: Read-optimized tables designed for analytical queries, slicing, and aggregation. Represented by the silver schema.

This separation supports efficient data flows while preserving lineage and reproducibility.

## Development Practices

- **Infrastructure as Code**: All services are installed and configured through modular, version-controlled Bash scripts located in `~/scr`. This approach supports repeatable system provisioning and reduces manual configuration errors.
  
- **Open-Source Only**: All core components are freely available and widely used in production environments. This ensures transparency, extensibility, and long-term viability.

- **Version Control**: Git is used to track all Python code, shell scripts, configuration files, and custom assets. The local repository is restricted to the `~/scr` directory to streamline backups and maintain clean system boundaries.

## Use Cases

This platform is suited for:

- Hands-on learning in modern data engineering
- Prototyping and testing pipeline orchestration
- Teaching open-source analytics stack design
- Exploring GenAI-supported development workflows

Its minimalist hardware footprint and educational emphasis make it ideal for STEM classrooms, bootcamps, independent learners, and civic technologists.
