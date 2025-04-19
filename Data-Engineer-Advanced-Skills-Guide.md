# Data Engineer Advanced Skills Guide

A comprehensive, tagged guide with concept explanations for developing advanced skills in data engineering.

---

## 1. CS Fundamentals

### Basic terminal usage `[general]`  
Use command-line interfaces (CLI) to navigate, run scripts, manage files, and control environments.  
**Concept:** The CLI allows powerful automation and scripting. Knowing commands like `ls`, `cd`, `grep`, and piping (`|`) unlocks Unix systems.

### Data structures & algorithms `[general]`  
Understand how data is organized and how to manipulate it efficiently.  
**Concept:** Learn arrays, lists, dictionaries (hash maps), trees, and graphs. Algorithmic thinking improves performance and reduces bottlenecks in ETL pipelines.

### APIs `[general]`  
Application Programming Interfaces define how programs interact.  
**Concept:** Understand how to call and parse API responses (often JSON). REST and GraphQL are dominant formats for accessing external or internal services.

### REST `[general]`  
A widely used web architecture style for APIs based on stateless calls.  
**Concept:** Learn HTTP methods (GET, POST, PUT, DELETE), status codes, and endpoints. Critical for integrating third-party and internal services.

### Structured vs unstructured data `[general]`  
Differentiate data with fixed schemas (tables) vs. free-form content (logs, PDFs).  
**Concept:** ETL strategies differ based on data structure. Use schema-on-read tools (e.g., Spark) for unstructured data.

### Serialisation `[general]`  
Convert data structures into a format for storage or transmission (e.g., JSON, Parquet).  
**Concept:** Learn formats like Avro, JSON, Protobuf, and Parquet. Understand trade-offs: human-readable vs efficient encoding.

### Linux `[general]`  
Most data platforms run on Linux; know basic ops and scripting.  
- **CLI:** Work within the shell (bash/zsh) to manage files and processes.  
- **Vim:** Text editor commonly found on all Linux systems.  
- **Shell scripting:** Automate workflows using `.sh` files.  
- **Cronjobs:** Schedule recurring jobs using cron.  
**Concept:** Become fluent in daily terminal tasks; it's essential for debugging and automation.

### How does the computer work? `[general]`  
Understand basic hardware, CPU, memory, and file I/O.  
**Concept:** Helps when tuning performance and debugging pipeline or storage latency.

### How does the Internet work? `[general]`  
Understand DNS, HTTP, TCP/IP, and routing.  
**Concept:** Critical for debugging data ingestion from external APIs or services.

### Git — Version control `[general]`  
Track changes, manage branches, and collaborate on code.  
**Concept:** Learn `git clone`, `commit`, `push`, `merge`, and `rebase`. Git is also used in data CI/CD workflows (e.g., dbt, Airflow DAGs).

### Math & statistics basics `[general]`  
Understand probability, distributions, averages, and basic inference.  
**Concept:** Useful for quality checks, anomaly detection, and working with ML teams.

---

## 2. Programming Languages

### Python `[personal]`  
A versatile language for scripting, ETL, APIs, dataframes, and orchestration.  
**Concept:** Know `pandas`, `sqlalchemy`, `requests`, and multiprocessing. Python dominates the modern DE stack.

### Java `[general]`  
Often used in enterprise tools (e.g., Hadoop, Kafka, Beam).  
**Concept:** Required to extend or debug JVM-based big data tools.

### Scala `[general]`  
Functional programming language for Spark and streaming workloads.  
**Concept:** Learn immutability, map/reduce operations, and Spark transformations.

### Go `[suggested addition]`  
Compiled language for building fast, concurrent systems.  
**Concept:** Some modern DE tools (e.g., Prometheus, Loki) use Go; useful for writing high-performance services.

---

## 3. Testing

### Unit testing `[general]`  
Validate individual components of a script or module.  
**Concept:** Learn `pytest` or `unittest` in Python. Test each function with mocks and assertions.

### Integration testing `[general]`  
Test how multiple components work together.  
**Concept:** Useful when testing Airflow DAGs, database connections, and API endpoints.

### Functional testing `[general]`  
Verify that the system performs as expected from an end-user perspective.  
**Concept:** Applies to entire pipeline runs or API inputs/outputs.

### Property-based testing `[suggested addition]`  
Test functions with a wide range of randomized inputs.  
**Concept:** Use tools like Hypothesis to ensure robustness of data transformations.

---
## 4. Database Fundamentals

### SQL `[general]`  
The standard language for querying and manipulating structured data in relational databases.  
**Concept:** Learn `SELECT`, `JOIN`, `GROUP BY`, subqueries, window functions, and CTEs.

### Normalisation `[general]`  
Organize data to eliminate redundancy and improve data integrity.  
**Concept:** Understand 1NF to 3NF and how denormalization can be used for analytics.

### ACID transactions `[general]`  
Ensure that database operations are Atomic, Consistent, Isolated, and Durable.  
**Concept:** Guarantees reliability in transactional systems, crucial for OLTP.

### CAP theorem `[general]`  
Describes trade-offs between Consistency, Availability, and Partition Tolerance in distributed systems.  
**Concept:** You can only have two out of three — know what your database prioritizes.

### OLTP vs OLAP `[general]`  
Distinguish between systems optimized for transactional processing vs analytical querying.  
**Concept:** OLTP (e.g., PostgreSQL) is row-oriented and normalized; OLAP (e.g., Redshift) is columnar and denormalized.

### Horizontal vs vertical scaling `[general]`  
Ways to increase capacity by adding machines or resources.  
**Concept:** Horizontal scaling (sharding/distribution); vertical scaling (larger server with more RAM/CPU).

### Dimensional modeling `[general]`  
Design schemas that optimize analytics performance.  
**Concept:** Use star or snowflake schemas with fact and dimension tables.

### Indexing strategies `[suggested addition]`  
Improve query performance by organizing data for fast access.  
**Concept:** Learn B-tree, bitmap, and hash indexes; understand when to index and how to interpret query plans.

### Query optimization `[suggested addition]`  
Tuning queries for speed and resource efficiency.  
**Concept:** Use `EXPLAIN ANALYZE`, reduce nested queries, avoid Cartesian products, and leverage indexes.

---

## 5. Relational Databases

### MySQL `[general]`  
A widely used open-source relational database known for simplicity and support.  
**Concept:** Good for basic transactional workloads and widely supported by CMSs and web stacks.

### PostgreSQL `[general]`  
A powerful, standards-compliant database with advanced features.  
**Concept:** Ideal for analytics, GIS, full-text search, and extensions like `PostGIS` or `TimescaleDB`.

### MariaDB `[general]`  
A community-developed fork of MySQL with enhanced performance.  
**Concept:** Drop-in MySQL replacement with enterprise features and better licensing.

### Amazon Aurora `[general]`  
A cloud-optimized, managed relational DB with high availability.  
**Concept:** Compatible with MySQL and PostgreSQL, provides fast storage replication and failover.

---

## 6. Non-Relational Databases (NoSQL)

### Document databases

#### MongoDB `[general]`  
Stores JSON-like documents with dynamic schemas.  
**Concept:** Flexible for applications that need unstructured or semi-structured storage.

#### Elasticsearch `[general]`  
Distributed document store and search engine.  
**Concept:** Great for logs, text search, and time-series dashboards.

#### Apache CouchDB `[suggested addition]`  
A document database with multi-master sync and offline-first capabilities.  
**Concept:** Useful for mobile and edge applications.

#### Azure CosmosDB `[suggested addition]`  
Globally distributed multi-model database service.  
**Concept:** Supports key-value, graph, document, and column models with low-latency global replication.

### Wide Column databases

#### Apache Cassandra `[general]`  
Highly scalable and available NoSQL database for large-scale writes.  
**Concept:** Great for time-series data with tunable consistency and ring-based distribution.

#### Apache HBase `[general]`  
A Hadoop-native, columnar store built on HDFS.  
**Concept:** Suited for sparse data and large scans; integrates tightly with Hadoop ecosystem.

#### Google Cloud Bigtable `[personal]`  
A high-performance, scalable wide-column database.  
**Concept:** Backend to Google’s Search and Analytics stack; good for petabyte-scale apps.

### Graph databases

#### Neo4j `[suggested addition]`  
Graph-native storage engine for relationships and paths.  
**Concept:** Ideal for social networks, recommendations, and fraud detection.

#### Amazon Neptune `[suggested addition]`  
Managed graph database with support for Gremlin and SPARQL.  
**Concept:** Scalable service for graph-based applications on AWS.

### Key-value stores

#### Redis `[personal]`  
In-memory key-value store for caching and fast lookups.  
**Concept:** Supports pub/sub, sorted sets, TTLs — used heavily in real-time applications.

#### Memcached `[suggested addition]`  
Simple in-memory caching system.  
**Concept:** Use for lightweight caching in microservices or read-heavy systems.

#### Amazon DynamoDB `[general]`  
Serverless key-value and document store with consistent performance.  
**Concept:** Scales automatically; pay-per-request pricing model with global tables and TTL.

---

## 7. Data Warehouses

### Snowflake `[general]`  
A cloud-native data platform with decoupled compute and storage.  
**Concept:** Supports near-infinite scale and concurrency; usage-based pricing.

### Presto `[suggested addition]`  
A distributed SQL engine for querying large datasets from various sources.  
**Concept:** Federated querying across Hive, S3, MySQL, Kafka, and more.

### Apache Hive `[general]`  
A SQL-like abstraction over Hadoop for batch querying.  
**Concept:** Converts SQL to MapReduce or Tez jobs; useful in legacy Hadoop stacks.

### Apache Impala `[suggested addition]`  
A fast SQL engine optimized for low-latency queries on Hadoop data.  
**Concept:** Interactive analytics over HDFS/Parquet without batch execution overhead.

### Amazon Redshift `[general]`  
A fully managed, columnar data warehouse optimized for analytical queries.  
**Concept:** Uses MPP architecture and SQL interface, good for AWS-native pipelines.

### Google BigQuery `[personal]`  
Serverless analytics engine with high concurrency and scalability.  
**Concept:** Great for cost-effective, fast, ad hoc analytics; supports federated queries.

### Azure Synapse `[suggested addition]`  
Unified platform for enterprise analytics and big data workloads.  
**Concept:** Combines SQL, Spark, and Data Explorer in one managed workspace.

### ClickHouse `[suggested addition]`  
High-speed, columnar OLAP database built for analytics.  
**Concept:** Ideal for real-time dashboards and large-scale event analytics.

---

## 8. Object Storage

### AWS S3 `[general]`  
Highly durable, scalable cloud object storage used in modern data lakes.  
**Concept:** Stores files (objects) in buckets with lifecycle policies and fine-grained access control (IAM).

### Azure Blob Storage `[suggested addition]`  
Microsoft's scalable object storage for unstructured data.  
**Concept:** Supports block, append, and page blobs for various use cases including backups and big data analytics.

### Google Cloud Storage `[suggested addition]`  
Scalable object storage with unified API and multi-region replication.  
**Concept:** Supports coldline and archival tiers for cost optimization.

### Apache Ozone `[suggested addition]`  
A distributed object store for big data workloads on Hadoop-compatible clusters.  
**Concept:** Designed to replace HDFS when object-store semantics are preferred.

---

## 9. Cluster Computing Fundamentals

### Apache Hadoop `[general]`  
Framework for distributed storage and processing of large datasets.  
**Concept:** Comprised of HDFS, YARN, and MapReduce; enables horizontal scaling of data workloads.

### HDFS `[general]`  
Hadoop Distributed File System designed to store large files across many nodes.  
**Concept:** Breaks files into blocks and replicates across machines for fault tolerance.

### MapReduce `[general]`  
A programming model for parallel processing across clusters.  
**Concept:** Separates logic into "Map" (processing) and "Reduce" (aggregation) stages.

### Lambda & Kappa architectures `[suggested addition]`  
Design patterns for combining batch and streaming analytics.  
**Concept:** Lambda uses separate batch/stream paths; Kappa simplifies architecture with only streaming pipelines.

### Managed Hadoop `[general]`  
Cloud-hosted Hadoop environments reduce infrastructure complexity.  
- **Amazon EMR**: AWS service for provisioning Hadoop/Spark clusters on demand.  
- **Google Dataproc**: Fast, managed Spark/Hadoop service with native GCP integration.  
- **Azure Data Lake**: Azure-native solution combining storage and analytics.  
**Concept:** Use managed platforms to avoid the overhead of maintaining your own distributed environment.

---

## 10. Data Processing

### Batch Processing

#### Apache Pig `[general]`  
Scripting platform for expressing data transformations on Hadoop.  
**Concept:** Provides a higher-level abstraction over raw MapReduce jobs.

#### Apache Arrow `[suggested addition]`  
Cross-language development platform for in-memory columnar data.  
**Concept:** Optimized for performance between systems like Pandas, Spark, and Parquet.

#### dbt (data build tool) `[personal]`  
SQL-based transformation tool with version control, tests, and documentation.  
**Concept:** Transform data in-warehouse using models, macros, and Jinja templating.

---

### Hybrid Processing

#### Apache Spark `[general]`  
Unified analytics engine for batch and stream processing with in-memory compute.  
**Concept:** Write transformations in Python, Scala, or SQL; use for ETL, ML, and graph workloads.

#### Apache Beam `[personal]`  
Programming model for unified batch and stream data processing.  
**Concept:** Write once and run on different runners like Spark, Flink, or Google Dataflow.

#### Apache Flink `[general]`  
Streaming-first engine with event-time processing and low-latency batch.  
**Concept:** Ideal for stateful real-time analytics on unbounded datasets.

#### Apache NiFi `[suggested addition]`  
Dataflow automation tool with a drag-and-drop interface.  
**Concept:** Used for ingesting, transforming, and routing data across systems.

---

### Streaming Processing

#### Apache Kafka `[personal]`  
A distributed event streaming platform and pub/sub message broker.  
**Concept:** Used for decoupling producers and consumers, buffering, and real-time ETL.

#### Apache Storm `[general]`  
A distributed stream processing framework for real-time computation.  
**Concept:** Good for low-latency event handling with topology-based design.

#### Apache Samza `[suggested addition]`  
Stream processing framework built on Kafka.  
**Concept:** Integrates well with Kafka and YARN; supports durable state and fault tolerance.

#### Amazon Kinesis `[suggested addition]`  
AWS-native real-time data ingestion and analytics platform.  
**Concept:** Offers data streams, analytics, and Firehose for serverless delivery to S3 or Redshift.

---

## Notes

- **Hybrid frameworks** like Beam and Flink unify real-time and batch logic.
- **Batch pipelines** often land in data warehouses or data lakes for long-term storage.
- **Streaming pipelines** power real-time dashboards, alerts, or machine learning inference.

---

## 11. Messaging Systems

### RabbitMQ `[general]`  
A widely-used message broker for asynchronous communication between components.  
**Concept:** Implements AMQP; ideal for task queues, RPC, or decoupled microservices.

### Apache ActiveMQ `[suggested addition]`  
Enterprise message broker with support for JMS and multiple protocols.  
**Concept:** Used in legacy Java-based messaging systems.

### Amazon SNS & SQS `[suggested addition]`  
Simple pub/sub and queue services on AWS.  
**Concept:** SNS (notifications) is push-based; SQS (queues) is pull-based — often used together.

### Google PubSub `[suggested addition]`  
A globally distributed messaging service for event-driven architectures.  
**Concept:** Ensures durable, scalable message delivery in GCP environments.

### Azure Service Bus `[suggested addition]`  
Enterprise-grade message broker supporting topics, queues, and dead-lettering.  
**Concept:** Best for .NET and Azure-centric architectures.

---

## 12. Workflow Scheduling

### Apache Airflow `[personal]`  
Open-source orchestration platform for authoring, scheduling, and monitoring pipelines as code.  
**Concept:** Write DAGs in Python; supports retries, SLA, and external dependencies.

### Google Composer `[suggested addition]`  
Managed Apache Airflow service on GCP.  
**Concept:** Offloads infrastructure management while keeping Airflow’s flexibility.

### Apache Oozie `[suggested addition]`  
A workflow scheduler for Hadoop jobs using XML configuration.  
**Concept:** Best suited for legacy Hadoop ecosystems.

### Luigi `[suggested addition]`  
A Python-based workflow tool developed by Spotify.  
**Concept:** Easier for quick pipelines, but less scalable than Airflow for enterprise needs.

---

## 13. Monitoring & Observability

### Prometheus `[general]`  
Open-source system monitoring and alerting toolkit.  
**Concept:** Pull-based metric collection using exporters and time-series storage.

### Datadog `[general]`  
A commercial monitoring platform with built-in integrations for cloud and containers.  
**Concept:** Visualize system health, alerts, and logs across the stack.

### Sentry `[general]`  
Real-time error tracking tool for applications.  
**Concept:** Great for debugging data apps or pipeline exceptions.

### Monte Carlo `[suggested addition]`  
Data observability platform for identifying pipeline breakage and schema drift.  
**Concept:** Offers data lineage and incident triaging for trust in analytics.

### Datafold `[suggested addition]`  
Data diffing tool to detect quality regressions between production and dev datasets.  
**Concept:** Useful during dbt model updates or migration testing.

### Soda Data `[suggested addition]`  
Open-source data quality monitoring framework.  
**Concept:** Write tests as assertions; useful for validating freshness, nulls, and thresholds.

### StatsD `[suggested addition]`  
Daemon for sending lightweight metrics from apps to time-series databases.  
**Concept:** Often paired with Graphite or Prometheus in legacy stacks.

---

## 14. Infrastructure as Code (IaC)

### Containers

#### Docker `[personal]`  
Platform for packaging and deploying apps in portable containers.  
**Concept:** Encapsulates environments and dependencies into repeatable units.

#### LXC `[suggested addition]`  
Linux-native lightweight containerization tool.  
**Concept:** Lower-level than Docker; useful for fine-grained control in devops.

---

### Container Orchestration

#### Kubernetes `[general]`  
The de facto standard for deploying and scaling containerized applications.  
**Concept:** Manages pods, services, deployments, and scaling policies declaratively.

#### Docker Swarm `[suggested addition]`  
Native clustering and orchestration for Docker.  
**Concept:** Easier than Kubernetes but less powerful and widely adopted.

#### Apache Mesos `[suggested addition]`  
Cluster manager that abstracts CPU, memory, and storage across systems.  
**Concept:** Supports complex multi-framework environments, now largely replaced by K8s.

#### GKE `[general]`  
Managed Kubernetes on Google Cloud.  
**Concept:** Simplifies cluster lifecycle management while preserving Kubernetes compatibility.

---

### Infrastructure Provisioning

#### Terraform `[personal]`  
Declarative tool for provisioning infrastructure using reusable modules.  
**Concept:** Supports multi-cloud and version-controlled IaC through `.tf` files.

#### Pulumi `[suggested addition]`  
IaC using general-purpose programming languages like Python or TypeScript.  
**Concept:** Ideal for developers who prefer imperative code over YAML/HCL.

#### AWS CDK `[general]`  
Infrastructure as code framework for AWS in TypeScript, Python, etc.  
**Concept:** Encapsulates AWS resources into reusable constructs.

---

## 15. CI/CD

### GitHub Actions `[general]`  
Native CI/CD automation platform built into GitHub.  
**Concept:** Trigger pipelines on pushes, PRs, or scheduled jobs using YAML workflows.

### Jenkins `[general]`  
Open-source automation server for building, testing, and deploying software.  
**Concept:** Highly customizable but can be complex to maintain at scale.

---

## Notes

- Monitoring pipelines is just as important as building them — always include observability.
- Infrastructure automation enables reproducibility and scale — essential for modern DE.
- CI/CD pipelines ensure tested code/data deployments and prevent regressions.

---

## 16. Identity and Access Management

### Active Directory `[general]`  
Microsoft's directory service for managing user identities and access permissions.  
**Concept:** Centralizes authentication and authorization in enterprise environments.

### Azure Active Directory `[suggested addition]`  
Microsoft’s cloud-based identity platform integrated with M365 and Azure services.  
**Concept:** Supports single sign-on, OAuth, and conditional access policies.

---

## 17. Data Security & Governance

### Legal compliance `[general]`  
Ensure systems meet regulatory standards (e.g., GDPR, HIPAA, CCPA).  
**Concept:** Understand data retention, consent, and breach notification requirements.

### Encryption `[general]`  
Protect sensitive data during storage (at rest) and transmission (in transit).  
**Concept:** Use TLS for transport, and AES-256 or envelope encryption for storage.

### Key management `[general]`  
Handle encryption keys securely using centralized solutions.  
**Concept:** Use tools like AWS KMS, Azure Key Vault, or HashiCorp Vault.

### Data governance & integrity `[general]`  
Establish frameworks to ensure data quality, lineage, and ownership.  
**Concept:** Define data stewards, naming standards, and metadata tracking across teams.

### Row- and column-level security `[suggested addition]`  
Restrict access to specific rows or columns within datasets.  
**Concept:** Use in tools like Power BI, Snowflake, and PostgreSQL RLS for secure analytics.

### Data anonymization and masking `[suggested addition]`  
Protect PII or sensitive attributes in shared datasets.  
**Concept:** Use hashing, tokenization, or pseudonymization for privacy.

---

## 18. Data Visualization

### Tableau `[general]`  
Visual analytics platform known for intuitive drag-and-drop dashboards.  
**Concept:** Great for business users; supports calculated fields and live/extract connections.

### Looker `[personal]`  
Modern BI platform based on semantic modeling via LookML.  
**Concept:** Promotes reusable data logic and governance-first analytics.

### Grafana `[general]`  
Open-source dashboard tool for visualizing time-series metrics.  
**Concept:** Used with Prometheus, Loki, or InfluxDB for infrastructure monitoring.

### Jupyter Notebook `[general]`  
Interactive environment for combining code, output, and documentation.  
**Concept:** Ideal for exploratory data analysis and communicating insights.

### Microsoft Power BI `[suggested addition]`  
Enterprise-grade analytics tool integrated with Microsoft ecosystem.  
**Concept:** Offers semantic models, row-level security, and DAX formulas.

---

## 19. Machine Learning Fundamentals

### Terminology `[general]`  
Understand key ML concepts to support collaboration and project scoping.  
**Concepts:**  
- **Supervised vs unsupervised learning**: Known vs unknown labels  
- **Classification vs regression**: Categorical vs continuous outputs  
- **Evaluation metrics**: Accuracy, precision, recall, F1, ROC AUC

### scikit-learn `[general]`  
Python ML library offering classical algorithms and preprocessing utilities.  
**Concept:** Good for fast experimentation and integration into data pipelines.

### TensorFlow `[personal]`  
Popular framework for scalable deep learning and ML deployment.  
**Concept:** Use for large neural nets, especially in production environments.

### Keras `[personal]`  
High-level neural network API that runs on top of TensorFlow.  
**Concept:** Easier prototyping interface that abstracts lower-level operations.

### PyTorch `[general]`  
Flexible deep learning library with dynamic computation graphs.  
**Concept:** Preferred by researchers; supports rapid experimentation and transfer learning.

---

## 20. Machine Learning Operations (MLOps)

### TensorFlow Extended (TFX) `[general]`  
Production-grade ML pipeline framework for TensorFlow models.  
**Concept:** Includes validation, transformation, training, and serving components.

### Kubeflow `[personal]`  
Kubernetes-native platform for deploying and managing ML workflows.  
**Concept:** Enables containerized ML pipelines with scalability and CI/CD integration.

### MLflow `[suggested addition]`  
Open-source platform for tracking experiments, packaging models, and deploying.  
**Concept:** Language-agnostic; integrates with scikit-learn, PyTorch, and more.

### Amazon SageMaker `[suggested addition]`  
Fully managed ML development and deployment platform on AWS.  
**Concept:** Supports Jupyter notebooks, AutoML, training clusters, and hosting.

### Google Cloud AI Platform `[suggested addition]`  
Managed platform for training, evaluating, and deploying ML models.  
**Concept:** Integrates with Vertex AI, BigQuery ML, and GCP’s serverless infrastructure.

---

## Notes

- Even if you're not building models, knowing ML concepts helps in pipeline design, collaboration, and observability.
- Visualization is key for operational insight and business adoption — even for backend engineers.
- Security and governance are increasingly non-optional in regulated or enterprise environments.

---

