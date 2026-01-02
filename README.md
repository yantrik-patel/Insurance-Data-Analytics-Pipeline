# Insurance-Data-Analytics-Pipeline

### Executive Summary

This project represents the design and delivery of a production-grade batch data pipeline for a large insurance organization.
The solution processes approximately 15 GB of data daily across multiple insurance domains and integrates legacy, non-cloud-native source systems into a modern AWS-based analytics ecosystem.

The platform was architected with an emphasis on operational safety, scalability, security and maintainability, reflecting the standards expected in regulated enterprise environments.

All details are generalized and sanitized to protect client confidentiality.


### Architectural Ownership

As the data engineer responsible for this solution, I led the end-to-end design and implementation of the ingestion, orchestration, and processing layers, including:

Secure integration with legacy source systems

- Workflow orchestration and concurrency control

- Fixed-width file parsing and schema-driven processing

- Large-scale CDC-based data loading

- Operational controls, observability and failure management


### Problem Context

The source system delivers daily batch files containing critical insurance data, including:

- Auto policies

- Property policies

- Claims data

##### Key challenges addressed:

- Source data hosted on a secured local drive, not natively accessible from AWS

- Legacy fixed-width (.DAT) file formats

- High table count (~180 downstream tables)

- Strict requirements around data consistency and reprocessing safety

- Prevention of overlapping or duplicate processing cycles

### High-Level Design

The platform follows a decoupled, control-driven batch architecture built on AWS managed services.

![Architecture_Diagram](https://github.com/user-attachments/assets/b6bc8db1-059f-40a8-a4b5-5cb705ef1370)


### Orchestration & Control Strategy
##### Polling-Based Triggering

- An hourly AWS Glue polling job monitors the source drive for new file arrivals

- Detection is based on file upload timestamps

- Polling is used intentionally to accommodate legacy source constraints

##### Cycle-Based Concurrency Control

To prevent overlapping executions:

- Each pipeline run is treated as a cycle

- A control table is maintained in PostgreSQL (AWS RDS)

- Only one cycle can be in an IN_PROGRESS state at any time

This design ensures idempotency, operational safety, and auditability, even with frequent polling.

### Workflow Execution (Glue Workflow)
  1. Cycle Initialization
     - Python Shell Glue job updates the control table
     - Marks the cycle as IN_PROGRESS
     - Enforces single-run execution across the platform

  2. Secure Source Ingestion
     - Files are copied from the secured local drive to Amazon S3
     - Credentials are retrieved dynamically from AWS Secrets Manager
     - No secrets are hard-coded or persisted in code
     
  3. Legacy Format Normalization
     - Fixed-width .DAT files are parsed using schema-driven logic
     - Data is validated, normalized and written as Parquet
     - Parquet serves as the canonical intermediate format for downstream processing
       
  4. CDC-Based Data Processing at Scale
     - A Glue Spark job processes ~180 target tables
     - CDC logic determines inserts, updates and deletes
     - Processing is metadata-driven to support extensibility
     - Data is written to PostgreSQL tables hosted on AWS RDS
       
  5. Cycle Finalization
     - A Python Shell Glue job marks the cycle as COMPLETED
     - Executed only after successful completion of all upstream steps
     - Enables safe progression to the next ingestion cycle
    
### Engineering Principles Applied

- Separation of concerns between detection, ingestion, transformation, and loading

- Metadata-driven processing to reduce code duplication

- Security-first design using AWS Secrets Manager

- Operational resilience through cycle locking and controlled orchestration

- Scalable Spark design optimized for batch workloads

- Enterprise observability via structured logging and control tables

### Business & Technical Impact

- Enabled reliable ingestion of 15 GB+ daily insurance data

- Modernized legacy fixed-width data into analytics-ready formats

- Reduced operational risk through strong concurrency controls

- Built a foundation that can scale with data volume and table growth

- Delivered a production-ready platform aligned with enterprise governance standards

### Why This Case Study Matters

This project demonstrates:

- Staff-level ownership of architecture and operational risk

- Real-world experience integrating legacy systems into cloud platforms

- Ability to design robust Glue Workflows beyond basic ETL

- Practical application of CDC at enterprise scale

- Strong alignment with data engineering best practices in regulated industries
