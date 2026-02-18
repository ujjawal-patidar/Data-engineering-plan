**PHASE 0: The Mental Model (Day 1)**

[SOURCE SYSTEMS] → [INGESTION] → [STORAGE] → [TRANSFORMATION] → [SERVING]
                         ↓              ↓              ↓              ↓
                    [ORCHESTRATION] [CATALOG] [QUALITY CHECKS] [MONITORING]

1. A business generates data (operational databases (OLTP), APIs, files, streams).
2. Ingestion: Getting Data Into Your Platform
    a. Batch Ingestion
        - Nightly data sync from DB
        - Daily API pull
        - Weekly vendor files
    
    b. Streaming Ingestion - Used when latency matters.
        used when needed example
        - Fraud detection
        - Real-time dashboards
        - User activity tracking
    
    c. Schema Handling
        Good pipelines:
        - Detect schema drift (schema changes in source DB)
        - Alert engineers
        - Handle backward compatibility

3. STORAGE — The Foundation
    - storage should me durable, scalable, Queryable, cheap
    - Layered Architecture:
        - Bronze (Raw) - Source of truth 
        - Silver (Cleaned) - fixied types, basic error, formats, but close to source data
        - Gold (Business-Level) - Highly curated.
            - Revenue metrics
            - Customer lifetime value
            - KPI tables
        
        - If a business metric is wrong: You can trace back:
            Gold → Silver → Bronze → Source

            Without layers:
            You lose traceability.

4. TRANSFORMATION — Where Meaning Is Created
    - This is where raw data becomes information.
    
    TYPES OF TRANSFORMATION
    - Cleaning - Remove invalid records, Normalize formats
    - Joining - Combine datasets
    - Aggregation

    Business Logic Layer

5. SERVING — Delivering Value
    - who used it : Analysts, Run SQL queries and dashboards.
    - Data Scientists

**Cross-Cutting Layers**
- ORCHESTRATION - The brain, Orchestration is software that:
    - Runs your data pipelines automatically
    - In the correct order
    - At the correct time
    - With failure handling

    example: 🔹 Apache Airflow, 🔹 Dagster

It is literally a control system for pipelines.

*How Engineers Use Orchestration*
Engineers:
    - Write pipeline code (Python/SQL)
    - Register tasks in orchestrator
    - Set schedules
    - Define dependencies
    - Then the tool:
    - Runs jobs
    - Logs results
    - Shows failures
    - Sends alerts

You monitor it on a dashboard.

- CATALOG — A data catalog is a system that helps people:- It stores information about datasets (metadata).
    A data catalog is software that:
    - Stores information about datasets
    - Helps people find data
    - Explains what data means
    - Shows data lineage
    
Data lineage = the history of where data came from and how it moved.


