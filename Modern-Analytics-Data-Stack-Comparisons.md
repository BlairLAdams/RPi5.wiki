# Modern Analytics Data Stack Comparisons

This document compares the key components of the modern analytics data stack across four deployment ecosystems:

- On-Prem / Open Source
- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)
- Microsoft Azure

Each layer includes common tools for ingestion, storage, transformation, orchestration, analysis, and governance.

---

## 🔧 Data Stack Component Comparison

| Layer                         | On-Prem / Open Source         | AWS                                 | GCP                                 | Azure                                |
|------------------------------|-------------------------------|--------------------------------------|--------------------------------------|---------------------------------------|
| **Data Lake Storage**        | HDFS, MinIO, CephFS, Apache Ozone | Amazon S3                          | Google Cloud Storage                | Azure Data Lake Storage Gen2         |
| **Data Warehouse / OLAP**    | ClickHouse, DuckDB, Druid     | Amazon Redshift, Athena             | BigQuery                           | Azure Synapse Analytics               |
| **Relational DB (OLTP)**     | PostgreSQL, MySQL, MariaDB    | Amazon RDS, Aurora                  | Cloud SQL, AlloyDB                  | Azure SQL DB, Azure PostgreSQL        |
| **Object Storage**           | MinIO, Ceph                   | Amazon S3                           | GCS                                 | Azure Blob Storage                    |
| **Stream Ingestion**         | Apache Kafka, Redpanda        | Kinesis Data Streams                | Pub/Sub                             | Azure Event Hubs                      |
| **Batch Ingestion / ETL**    | Airbyte, Apache Nifi, Singer  | AWS Glue, Data Pipeline             | Cloud Dataflow, Composer            | Azure Data Factory, Synapse Pipelines |
| **Streaming Processing**     | Apache Flink, Kafka Streams   | Kinesis Analytics, MSK + Flink      | Dataflow (Apache Beam)              | Azure Stream Analytics                |
| **Orchestration**            | Apache Airflow, Dagster       | MWAA (Managed Airflow), Step Functions | Composer (Managed Airflow)       | Data Factory, Synapse Pipelines       |
| **Data Transformation (ELT)**| dbt-core                      | dbt Cloud on ECS, Lambda, Glue      | dbt Cloud on BigQuery               | dbt Cloud on Synapse, SQL DB          |
| **Metadata Catalog**         | Amundsen, DataHub, OpenMetadata | AWS Glue Data Catalog              | Google Data Catalog                 | Microsoft Purview                     |
| **Data Lineage**             | Marquez, OpenLineage          | AWS Glue + OpenLineage              | Data Catalog + Lineage              | Purview + Lineage API                 |
| **BI / Visualization**       | Superset, Metabase, Redash    | QuickSight                          | Looker, Data Studio                 | Power BI                              |
| **Lakehouse Query Layer**    | Trino, Presto, Dremio         | Athena, Redshift Spectrum           | BigQuery (federated), Dremio Cloud  | Synapse Serverless SQL, ADX           |
| **Governance / Security**    | Apache Ranger, Vault, OPA     | Lake Formation, IAM, Macie          | IAM, DLP, Dataplex                  | Azure Purview, Defender for Cloud     |
| **Access Control**           | OPA, Keycloak                 | IAM, Lake Formation                 | IAM, VPC-SC                         | Azure AD, RBAC                        |
| **Observability**            | Great Expectations, Soda SQL  | CloudWatch, Monte Carlo (3P)        | Dataplex, Cloud Logging             | Azure Monitor, Data Observability SDK |
| **ML Integration**           | MLflow, Kubeflow, JupyterHub  | SageMaker, EMR Notebooks            | Vertex AI, Colab, AI Platform       | Azure ML, Synapse ML                  |

---

## 🧠 Governance Tooling Highlights

| Governance Area      | AWS                         | GCP                          | Azure                          | Open Source / Hybrid              |
|----------------------|-----------------------------|------------------------------|--------------------------------|-----------------------------------|
| **Metadata Catalog** | Glue Data Catalog           | Google Data Catalog          | Microsoft Purview              | Amundsen, DataHub, OpenMetadata   |
| **Lineage**          | Glue + OpenLineage          | Lineage (Data Catalog Preview)| Purview Lineage                | Marquez, OpenLineage              |
| **Classification**   | Macie, Glue Tags            | DLP / Dataplex               | Purview Classifications        | Great Expectations, Soda Checks   |
| **Access Policies**  | IAM, Lake Formation          | IAM, VPC-SC                  | Azure RBAC, Purview Policies   | OPA, Ranger                       |
| **Security & Audit** | CloudTrail, Macie           | Audit Logs, DLP              | Defender, Azure Monitor        | Vault, ELK Stack, Open Policy Agent |

---

## 📦 Common Use Case Mappings

| Use Case                              | Preferred Stack Example                                |
|---------------------------------------|--------------------------------------------------------|
| Lightweight, portable analytics       | DuckDB + dbt-core + Superset                          |
| Serverless analytics with ML          | BigQuery + Vertex AI + Looker                         |
| High-governance enterprise BI         | Synapse + Purview + Power BI                          |
| Real-time analytics with pipelines    | Kafka + Flink + ClickHouse or Redshift                |
| Data mesh with semantic governance    | dbt Cloud + Catalog + BI on domain-owned stacks       |

---

## 🔍 Observability and Data Quality Tools

| Category              | Examples                                                  |
|-----------------------|-----------------------------------------------------------|
| **Data Validation**   | Great Expectations, Soda SQL, dbt tests                   |
| **Pipeline Monitoring** | Airflow UI, Prefect Cloud, Dagster UI                  |
| **Data Drift / Anomalies** | Monte Carlo, Databand, Bigeye, OpenMetadata alerts |
| **Logging & Metrics** | Prometheus, ELK Stack, CloudWatch, Azure Monitor         |

---

## 📚 References

- [https://www.getdbt.com](https://www.getdbt.com) – dbt transformation framework  
- [https://openmetadata.io](https://openmetadata.io) – Open-source metadata and governance  
- [https://aws.amazon.com/lake-formation/](https://aws.amazon.com/lake-formation/) – AWS governance & security  
- [https://cloud.google.com/dataplex](https://cloud.google.com/dataplex) – GCP metadata and data mesh  
- [https://azure.microsoft.com/en-us/services/purview/](https://azure.microsoft.com/en-us/services/purview/) – Microsoft Purview governance platform

