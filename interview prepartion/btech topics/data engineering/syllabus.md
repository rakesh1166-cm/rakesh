# DATA ENGINEERING - SYLLABUS

## Module 1: Foundations of data engineering

- Role of a data engineer vs a data scientist vs a data analyst
- The data engineering lifecycle: generation, storage, ingestion, transformation, and serving
- OLTP versus OLAP systems
- ETL versus ELT architecture patterns
- Batch processing versus stream processing

## Module 2: Databases and storage systems

- Relational databases: normalization, indexing, transactions, ACID
- NoSQL databases: key-value, document, column-family, and graph stores
- Data warehouses versus data lakes versus data lakehouses
- File formats: CSV, JSON, Avro, Parquet, and ORC
- Row-oriented versus columnar storage
- Object storage (S3, Azure Blob Storage, Google Cloud Storage)

## Module 3: Data modeling

- Conceptual, logical, and physical data models
- Star schema and snowflake schema
- Fact tables and dimension tables
- Slowly Changing Dimensions (SCD types 0-6)
- Data vault modeling
- Normalization versus denormalization trade-offs

## Module 4: Data ingestion and integration

- Batch ingestion versus streaming ingestion
- Change Data Capture (CDC)
- Message queues and event streaming: Kafka, Kinesis, Pub/Sub
- API, webhook, and file-based ingestion
- Data integration/connector tools (Fivetran, Airbyte, custom connectors)

## Module 5: Data transformation and distributed processing

- ETL versus ELT pipeline design
- Distributed processing frameworks: Apache Spark, Hadoop MapReduce
- SQL-based transformation layers (dbt - data build tool)
- Data cleaning, deduplication, and validation
- Window functions and aggregations at scale

## Module 6: Workflow orchestration

- DAGs (Directed Acyclic Graphs) for pipeline scheduling
- Apache Airflow, Prefect, and Dagster
- Dependency management, retries, and backfilling
- Scheduling and SLA management

## Module 7: Streaming and real-time data engineering

- Stream processing concepts: windowing, watermarks, event time versus processing time
- Apache Kafka, Kafka Streams, Apache Flink, Spark Structured Streaming
- Exactly-once versus at-least-once processing semantics
- Real-time analytics and alerting use cases

## Module 8: Data quality, governance, and observability

- Data quality dimensions: accuracy, completeness, consistency, timeliness
- Data validation frameworks (Great Expectations, dbt tests)
- Data lineage and data cataloging
- Data governance, access control, and compliance (GDPR, data privacy)
- Pipeline monitoring, alerting, and data-freshness SLAs

## Module 9: Cloud data platforms

- Cloud data warehouses: Snowflake, BigQuery, Redshift
- Managed ETL/orchestration services (AWS Glue, Azure Data Factory)
- Data lake architecture on the cloud (S3 + Athena/Presto)
- Cost optimization and scaling strategies

## Module 10: Data engineering for machine learning and analytics

- Feature stores and feature pipelines
- Data pipelines feeding ML training and inference
- Batch scoring versus real-time inference pipelines
- Data versioning (DVC, lakeFS)

## Module 11: Performance, scalability, and reliability

- Partitioning and sharding strategies
- Pipeline fault tolerance and idempotency
- Backpressure and throughput management
- Cost versus performance trade-offs

## Module 12: Tools, programming, and DevOps for data engineering

- Python for data engineering (pandas, PySpark)
- SQL mastery: window functions, CTEs, query optimization, execution plans
- Infrastructure as Code basics (Terraform) for data infrastructure
- Version control and CI/CD for data pipelines
