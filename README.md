# 🛠️ Data Engineering Series

**34 hand-drawn style PDF study notes · 503 pages** – a complete path from Linux and SQL to Spark, streaming, lakehouses, cloud platforms, reliability and system design.

Most code in these notes was actually run (Python, DuckDB SQL, Bash, Git, dbt, PySpark, Spark Structured Streaming, Delta Lake, Iceberg, OpenTofu), and the outputs shown are real. Cloud-only services (Databricks, Azure, GCP, Kafka clusters) are shown as you'd write them. Simulated data is labelled.

## How to use

- Go stage by stage: each stage builds on the previous one.
- Click a note to read it in the browser, or use **Download raw file** to save the PDF.

## Learning path

### 1. Foundations

| # | Note | Pages | What it covers |
|---|---|---|---|
| 1 | [Data Engineering Foundations](./Data_Engineering_Foundations_Notes_Aniket_Patil.pdf) | 21 | What data engineers do, roles, the lifecycle, source systems, batch vs streaming, storage types, row vs columnar, ETL vs ELT, a first pipeline, idempotency and incremental loads, DAGs, data quality, partitioning, distributed systems, the modern stack, cloud, cost, security and engineering practices |
| 2 | [CS Basics for Data Engineers](./Computer_Science_Basics_for_Data_Engineers_Notes_Aniket_Patil.pdf) | 18 | Latency numbers, bytes and UTF-8, floats vs decimals, Big-O, core data structures, hashing, sorting and external sort, join algorithms, larger-than-memory processing, compression, threads and processes, race conditions, APIs and retries, B-tree indexes, Bloom filters and HyperLogLog |
| 3 | [Linux & Bash](./Linux_and_Bash_Notes_Aniket_Patil.pdf) | 23 | Filesystem and navigation, files, permissions, grep and find, cut, sort, uniq, awk, sed, pipes and redirection, compression, variables and exit codes, a production-style pipeline script, loops, processes, cron, SSH and rsync, jq, disk and environment, and Bash data checks |

### 2. Core tools

| # | Note | Pages | What it covers |
|---|---|---|---|
| 4 | [Git & GitHub](./Git_and_GitHub_Notes_Aniket_Patil.pdf) | 17 | Repositories, staging and commits, .gitignore and secrets, history and blame, branching, merge conflicts, remotes, rebase vs merge, undoing mistakes, tags and bisect, pull requests and reviews, branch protection, GitHub Actions CI, notebooks and data in Git |
| 5 | [Python for Data Engineers](./Python_for_Data_Engineers_Notes_Aniket_Patil.pdf) | 20 | Project structure, environments, type hints and dataclasses, Pydantic validation, files and Parquet, generators, retries and context managers, JSON logging, configuration, a real paginated API with rate limits, databases and SQL injection, pandas vs Polars vs DuckDB, nested JSON, pytest and CLIs |
| 6 | [Advanced SQL for Engineers](./Advanced_SQL_for_Engineers_Notes_Aniket_Patil.pdf) | 20 | Execution order and plans, CTEs and materialisation, ROWS vs RANGE frames, sessionisation, deduplication, MERGE and upserts, incremental loads, CDC apply, SCD type 2, JSON and arrays, ROLLUP and CUBE, date spines, data quality and reconciliation, performance, transactions and DDL |

### 3. Storage

| # | Note | Pages | What it covers |
|---|---|---|---|
| 7 | [Database Internals](./Database_Internals_Notes_Aniket_Patil.pdf) | 15 | Components of a database, pages, B-tree indexes, composite and covering indexes, write cost, LSM trees, write-ahead logging, MVCC snapshots, the optimiser and statistics, columnar internals and zone maps, partitioning, sharding and replication, vacuum and maintenance, OLTP vs OLAP |
| 8 | [NoSQL Databases](./NoSQL_Databases_Notes_Aniket_Patil.pdf) | 13 | Key-value, document, wide-column, graph and vector databases: Redis caching, MongoDB documents and modelling, Cassandra partition keys, DynamoDB single-table design, graph fraud rings, vector similarity search, extracting NoSQL data into the warehouse and choosing the right database |
| 9 | [File Formats](./File_Formats_Notes_Aniket_Patil.pdf) | 14 | CSV traps, JSON vs JSON Lines, Parquet internals, column pruning and predicate pushdown, compression codecs, Avro and schema evolution, ORC and Arrow, a full size and speed comparison, the small files problem and choosing formats per pipeline layer |

### 4. Modelling & pipelines

| # | Note | Pages | What it covers |
|---|---|---|---|
| 10 | [Data Modelling & Warehousing](./Data_Modelling_and_Warehousing_Notes_Aniket_Patil.pdf) | 13 | Kimball, Inmon, Data Vault, OBT and medallion; warehouse layers; building star schemas; surrogate key strategies; incremental SCD with late data and point-in-time joins; inferred members; conformed dimensions; Data Vault hubs, links and satellites; physical design and standards |
| 11 | [ETL & ELT Patterns](./ETL_and_ELT_Patterns_Notes_Aniket_Patil.pdf) | 13 | Write–audit–publish, atomic swaps and blue/green tables, partition overwrite and backfills, late data and look-back windows, quarantine and dead-letter tables, checkpointing, metadata-driven pipelines, schema drift, streaming windows and watermarks, tools and anti-patterns |
| 12 | [Data Ingestion](./Data_Ingestion_Notes_Aniket_Patil.pdf) | 13 | Landing zones and metadata columns, manifests and exactly-once file loads, chunked database extraction, incremental extraction and its blind spots, change data capture, incremental API syncs with state, streaming offsets and replays, snapshot diffs, tools and monitoring |

### 5. Transform & orchestrate

| # | Note | Pages | What it covers |
|---|---|---|---|
| 13 | [dbt Deep Dive](./dbt_Deep_Dive_Notes_Aniket_Patil.pdf) | 19 | Projects, seeds, sources and staging, ref() and the DAG, materialisations, generic and singular tests, severity and contracts, incremental models with look-back, snapshots for SCD2, Jinja and macros, docs and lineage, environments and slim CI, conventions |
| 14 | [Orchestration (Airflow & co.)](./Orchestration_Notes_Aniket_Patil.pdf) | 15 | Why not cron, core concepts and task states, a working mini orchestrator, Airflow architecture and TaskFlow DAGs, schedules, data intervals and catch-up, operators, sensors and XCom, retries and alerts, dynamic task mapping, Dagster assets, Prefect flows, orchestrating dbt and Spark, best practices |
| 15 | [Docker & Kubernetes](./Docker_and_Kubernetes_Notes_Aniket_Patil.pdf) | 14 | Containers vs VMs, images and registries, good Dockerfiles, layer caching, small and secure images, volumes and configuration, Docker Compose stacks, Kubernetes objects, Jobs and CronJobs, resources, scheduling and autoscaling, Airflow and Spark on Kubernetes, and debugging pods |

### 6. Big data

| # | Note | Pages | What it covers |
|---|---|---|---|
| 16 | [Spark Internals](./Spark_Internals_Notes_Aniket_Patil.pdf) | 15 | Driver and executors, jobs, stages and tasks, lazy evaluation, partitions, narrow vs wide transformations and shuffles, the Catalyst optimiser, broadcast vs sort-merge joins, data skew and salting, adaptive query execution, caching and memory, writing files, UDF performance and tuning |
| 17 | [Streaming: Kafka, Spark & Flink](./Streaming_Notes_Aniket_Patil.pdf) | 15 | Batch vs streaming, topics, partitions and offsets, Kafka architecture and durability, keys and consumer groups, delivery semantics, Kafka Connect and Debezium CDC, event time, windows and watermarks, a real Spark Structured Streaming job with late data and checkpoints, stream joins, Flink SQL, managed services and lag monitoring |
| 18 | [Lakehouse Table Formats: Delta, Iceberg, Hudi](./Lakehouse_Table_Formats_Notes_Aniket_Patil.pdf) | 10 | Why table formats exist, the Delta transaction log, MERGE, time travel and schema evolution, OPTIMIZE / Z-order / Liquid Clustering / VACUUM, Iceberg metadata and hidden partitioning, Hudi CoW vs MoR, choosing a format, medallion design and performance |

### 7. Cloud

| # | Note | Pages | What it covers |
|---|---|---|---|
| 19 | [Databricks](./Databricks_Notes_Aniket_Patil.pdf) | 10 | Platform architecture, compute choices and DBU cost, Unity Catalog governance, Auto Loader and Lakeflow Connect, Lakeflow Declarative Pipelines with expectations and AUTO CDC, Lakeflow Jobs, Asset Bundles and CI/CD, performance tuning with system tables, and interview questions |
| 20 | [Azure Data Engineering](./Azure_Data_Engineering_Notes_Aniket_Patil.pdf) | 9 | The Azure data platform, ADLS Gen2, Azure Data Factory pipelines, triggers and metadata-driven loads, Synapse serverless and dedicated SQL, Event Hubs and Stream Analytics, identity, Key Vault and private networking, and interview questions |
| 21 | [GCP Data Engineering](./GCP_Data_Engineering_Notes_Aniket_Patil.pdf) | 9 | The GCP data platform, BigQuery architecture and pricing, partitioning and clustering, loading and MERGE, nested data, Dataflow and Apache Beam, Pub/Sub, Datastream and Cloud Composer, IAM, policy tags and cost control, and interview questions |

### 8. Reliability

| # | Note | Pages | What it covers |
|---|---|---|---|
| 22 | [Data Quality & Observability](./Data_Quality_and_Observability_Notes_Aniket_Patil.pdf) | 9 | Quality dimensions, SQL check frameworks, pandera schemas, quarantining bad rows, data contracts, anomaly detection on row counts, freshness and SLA monitors, the five pillars of observability, incident handling and tools |
| 23 | [Data Governance, Catalog, Lineage & Security](./Data_Governance_and_Security_Notes_Aniket_Patil.pdf) | 9 | Governance pillars and privacy laws, metadata catalogs, PII detection, masking, keyed hashing and tokenisation, RBAC and ABAC with row filters and column masks, lineage impact analysis, retention, erasure and audit |
| 24 | [CI/CD & DataOps](./CICD_and_DataOps_Notes_Aniket_Patil.pdf) | 11 | DataOps principles, testable project structure, pytest unit tests, the data testing pyramid, ruff, sqlfluff and pre-commit hooks, GitHub Actions CI with dbt slim CI and OIDC, blue-green table deploys, environments and promotion |

### 9. Advanced platform

| # | Note | Pages | What it covers |
|---|---|---|---|
| 25 | [Terraform & Infrastructure as Code](./Terraform_and_IaC_Notes_Aniket_Patil.pdf) | 10 | Why IaC, HCL blocks, variables with validation, for_each, plan and apply, reading plans and drift, state and remote backends with locking, modules and environments, data platform resources for Azure, Databricks and AWS, and Terraform in CI/CD |
| 26 | [FinOps & Cost Optimisation](./FinOps_for_Data_Notes_Aniket_Patil.pdf) | 9 | The FinOps lifecycle, cost drivers of data platforms, tag-based cost allocation, unit economics, idle and oversized compute, storage tiering and query cost, commitments and break-even, budgets, guardrails and culture |
| 27 | [Reverse ETL & Semantic Layers](./Reverse_ETL_and_Semantic_Layers_Notes_Aniket_Patil.pdf) | 9 | Activating warehouse data, reverse ETL use cases, diff-based syncs, batching, retries and idempotent upserts, the semantic layer, dbt MetricFlow definitions, a working metric compiler on DuckDB, semantic layer options and interview questions |

### 10. Get hired

| # | Note | Pages | What it covers |
|---|---|---|---|
| 28 | [Data Pipelines for AI & ML](./Data_Pipelines_for_AI_Notes_Aniket_Patil.pdf) | 10 | What AI systems need from data engineering, the RAG ingestion pipeline, structure-aware chunking, embeddings and vector search, incremental re-indexing, retrieval evaluation with recall@k and MRR, point-in-time feature joins, feature stores, training data deduplication and governance |
| 29 | [Data System Design](./Data_System_Design_Notes_Aniket_Patil.pdf) | 9 | A repeatable interview framework, back-of-the-envelope estimation, four worked designs (real-time quick-commerce analytics, clickstream, CDC lakehouse, ML feature platform), common deep dives, technology choices, practice prompts and a self-review checklist |
| 30 | [Data Engineering Interview Guide](./Data_Engineering_Interview_Guide_Notes_Aniket_Patil.pdf) | 10 | Interview rounds and a 6-week plan, SQL patterns solved (top-N, latest state, streaks, sessions), Python coding problems, a data modelling walkthrough, rapid-fire concept questions, STAR stories, resume bullets, portfolio projects and questions to ask |

### Bonus: platform deep dives

Longer notes on specific platforms, from the earlier quick-notes collection.

| # | Note | Pages | What it covers |
|---|---|---|---|
| 31 | [PySpark](./PySpark_Notes_Aniket_Patil.pdf) | 26 | How Spark runs code, DataFrames, joins, windows, Spark SQL, partitions, UDFs, tuning, Delta basics, a mini pipeline project – real Spark outputs |
| 32 | [AWS for Data](./AWS_for_Data_Notes_Aniket_Patil.pdf) | 26 | S3 data lakes, IAM, Glue Data Catalog, Athena, Redshift, Lambda, streaming, Step Functions and EventBridge, security, cost, reference architectures |
| 33 | [Microsoft Fabric](./Microsoft_Fabric_Notes_Aniket_Patil.pdf) | 24 | OneLake, lakehouse vs warehouse, Data Factory and Dataflow Gen2, Spark notebooks, Delta, Direct Lake, Real-Time Intelligence, capacities, Git/CI-CD, DP-600 |
| 34 | [Cloud Data Warehouses: Snowflake & BigQuery](./Cloud_Data_Warehouse_Notes_Snowflake_BigQuery_Aniket_Patil.pdf) | 25 | Snowflake architecture and credits, BigQuery slots and pricing, loading, SQL differences, partitioning and clustering, semi-structured data, time travel, security, cost |

---

**Author:** Aniket Patil · Senior Data Analyst, Pune  
[Portfolio](https://aniketvpatil1144.github.io) · [LinkedIn](https://www.linkedin.com/in/aniket-v-patil) · [GitHub](https://github.com/aniketvpatil1144)

Other series: [📊 Data Analyst Series](https://github.com/aniketvpatil1144/Data_Analyst_Series)

If these notes help you, a ⭐ on the repo is appreciated. Free to read and share for learning; please credit the author.
