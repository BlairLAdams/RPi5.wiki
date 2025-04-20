# Raspberry Pi 5 Analytics Stack Overview  
## Thin Client, Fat Server Architecture with Governance

---

## Project Description

This project implements a modular, low-cost data analytics and observability stack on a Raspberry Pi 5 running Pi OS Lite. It serves as a demonstration platform for edge analytics, monitoring, and data governance. The stack is designed to reflect real-world architecture patterns, including OLTP and OLAP data layers, and supports both batch and real-time analytics and **system monitoring**.

The stack prioritizes:
- Open-source tools
- Infrastructure as code
- Git-based configuration management
- Secure service access via reverse proxy
- Data pipeline governance and reproducibility
- Real-time observability of system health and resource usage
- Edge deployment realism

---

## Core Stack Components

### 1. Raspberry Pi OS Lite

- **What:** A minimal Debian-based Linux OS optimized for Raspberry Pi.
- **Why:** Lightweight, headless, and ideal for small-form-factor automation and monitoring tasks.
- **How:** Flashed to microSD or SSD; all services run on ARM64 architecture. SSH is used for remote access.

---

### 2. Git

- **What:** Version control for scripts, configs, and documentation.
- **Why:** Ensures reproducibility, collaboration, and safe rollback of changes.
- **How:** Scripts and dashboards are tracked in a local Git repo and pushed to GitHub. SSH keys are used for access.

---

### 3. Visual Studio Code (VS Code)

- **What:** Remote-first Integrated Development Environment (IDE).
- **Why:** Provides efficient remote file editing, Git operations, terminal access, and Python development from a desktop machine.
- **How:** Uses the Remote SSH extension to connect to the Pi. Authentication is handled with SSH keys. Git, Python virtual environments, and terminal sessions are fully integrated.

---

### 4. PostgreSQL

- **What:** The primary OLTP database for structured data storage.
- **Why:** Reliable, SQL-compliant, open-source RDBMS for ingesting sensor data, measurements, and reference tables.
- **How:** Installed via package manager; schemas follow medallion architecture (bronze, silver).

---

### 5. Python

- **What:** Primary scripting language for ETL, orchestration, and monitoring.
- **Why:** Flexible, well-supported, and integrates with all components.
- **How:** Python virtual environment lives in `~/scr/venv`; libraries include `polars`, `sqlalchemy`, `psycopg2`, and `pint`.

---

### 6. Node Exporter

- **What:** Lightweight system metrics exporter for Linux nodes.
- **Why:** Enables real-time system monitoring (CPU, memory, disk, network) for the Pi.
- **How:** Exposes metrics at `:9100/metrics`; scraped by Prometheus.

---

### 7. Prometheus

- **What:** Time-series database for collecting and querying real-time metrics.
- **Why:** Captures system performance data and enables alerting and visualization.
- **How:** Pulls metrics from Node Exporter and stores them for Grafana dashboards and potential alerts.

---

### 8. Grafana

- **What:** Visualization layer for time-series and operational data.
- **Why:** Enables real-time dashboards for system health and resource usage.
- **How:** Dashboards load metrics from Prometheus. JSON layouts and INI configs are stored in Git.

---

### 9. Metabase

- **What:** Lightweight BI and data exploration tool.
- **Why:** Provides query, filter, and chart interfaces for PostgreSQL (silver-layer) analytics.
- **How:** Connects to PostgreSQL via JDBC; dashboards reflect refined OLAP-style views.

---

### 10. dbt (data build tool)

- **What:** SQL-based modeling layer for transforming bronze data into analytic silver views.
- **Why:** Enables declarative, versioned transformations with full lineage and test support.
- **How:** Models and macros are stored in `~/scr/06_dbt`; runs on the PostgreSQL backend.

---

### 11. Dagster

- **What:** Python-based orchestrator for managing data pipelines.
- **Why:** Provides data asset definitions, scheduling, observability, and modular pipeline control.
- **How:** Dagster project lives in `~/scr/07_dagster`; runs via webserver on port 3300; orchestrates ETL from CSV to PostgreSQL.

---

### 12. NGINX

- **What:** Lightweight, high-performance reverse proxy and web server.
- **Why:** Enables secure, unified access to local services (e.g., Grafana, Metabase, Dagster) via HTTP(s), with optional authentication and TLS.
- **How:** Configured to proxy traffic to internal ports (e.g., `localhost:3000`, `:3300`) and serve public-facing dashboards under named virtual hosts or port aliases.

---

## Architecture Summary

```plaintext
[ CSV / Sensor Data ]
        ↓
[ Python ETL Scripts ]
        ↓
[ PostgreSQL (bronze → silver) ]
        ↓              ↘
[ dbt Models ]     [ Metabase Dashboards ]
        ↓
[ Dagster Pipelines ]
        ↓
[ Real-Time Monitoring: Node Exporter → Prometheus → Grafana ]
        ↓
[ Secure Access via NGINX Reverse Proxy ]
        ↓
[ Developer Workflow: Git + VS Code over SSH ]
