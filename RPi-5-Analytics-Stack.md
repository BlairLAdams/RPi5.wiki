# RPi 5 Analytics Stack  
## Thin Client, Fat Server Architecture with Governance

---

This project showcases a **modular, low-cost data analytics and observability stack** deployed on a **Raspberry Pi 5** running **Pi OS Lite (Bookworm)**. Designed to reflect practical architecture patterns, it demonstrates **edge analytics with governance** using open-source tooling and infrastructure-as-code. The stack supports **OLTP and OLAP workloads** across both batch and real-time flows, with full visibility into system health, performance, and data lineage.

Maintained by a single developer via SSH, the system is a reproducible template for simulating enterprise-grade practices on constrained hardware.

---

**Raspberry Pi OS Lite**  
A minimal Debian-based distribution selected for its headless, lightweight footprint. It is flashed to a microSD card and accessed via SSH to emulate edge deployment conditions.

**Git**  
All scripts, configurations, and dashboards are tracked in a Git repository. SSH keys manage secure access, enabling rollback, collaboration, and infrastructure versioning.

**Visual Studio Code (Remote)**  
Remote SSH integration with VS Code allows the developer to manage the Pi from a desktop environment. This supports inline Git usage, terminal access, and Python development directly on the target system.

**PostgreSQL**  
Serves as the **OLTP data store** for sensor readings, reference tables, and structured logs. Its schema follows the **medallion architecture** (bronze and silver), enabling clear data lineage and progressive refinement.

**Python**  
Used throughout for **ETL scripting**, orchestration, and integration. A dedicated virtual environment (`~/scr/venv`) contains core libraries like `polars`, `sqlalchemy`, and `pint`.

**Node Exporter**  
Lightweight exporter that exposes live Linux system metrics (CPU, RAM, disk, network) on port `:9100`. It is the first link in the real-time observability chain.

**Prometheus**  
Pulls metrics from Node Exporter on a scheduled interval. Stores time-series data used for dashboard visualizations and potential alerting.

**Grafana**  
Provides the **visualization layer** for operational metrics. Dashboards track system health and performance using Prometheus data. Layouts and configurations are stored in Git.

**Metabase**  
Acts as a **lightweight BI layer** over PostgreSQL’s silver tables. Offers drag-and-drop charting, filtering, and dashboarding capabilities without requiring code—ideal for OLAP exploration.

**dbt (data build tool)**  
Manages **SQL-based data transformations**, converting bronze data into tested, normalized silver views. All transformation models are stored in `~/scr/06_dbt`.

**Dagster**  
Handles **data orchestration**, asset scheduling, and pipeline observability. Operates via a local webserver on port `3300` and executes ETL pipelines from CSV to PostgreSQL using Python-defined assets.

**NGINX**  
Provides a secure reverse proxy for accessing internal services (Grafana, Metabase, Dagster). Supports TLS encryption and optional authentication to simulate real-world access patterns and security posture.

---

### Architecture Overview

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
