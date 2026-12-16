# Databricks SQL Warehouse with AI Chatbot

A learning project covering **Databricks SQL Warehouse**: compute types and sizing, the SQL editor, parameters and snippets, dimensional modeling, streaming tables, incremental loads, SCD, Auto CDC, Delta Live Tables, query profiling and caching, scheduling, alerts, job orchestration and the AI assistant that turns natural language into SQL.

---

## Table of Contents
1. [SQL Warehouse Overview](#sql-warehouse-overview)
2. [Warehouse Types](#warehouse-types)
3. [Sizing and Scaling](#sizing-and-scaling)
4. [Lakehouse Basics](#lakehouse-basics)
5. [SQL Editor Features](#sql-editor-features)
6. [Data Modeling and Loading](#data-modeling-and-loading)
7. [Pipelines: DLT and Auto CDC](#pipelines-dlt-and-auto-cdc)
8. [Performance](#performance)
9. [Automation](#automation)
10. [AI Chatbot](#ai-chatbot)
11. [Suggested Repository Structure](#suggested-repository-structure)

---

## SQL Warehouse Overview
Databricks SQL Warehouse is a SQL compute engine in the Lakehouse Platform. It runs SQL queries, builds dashboards and does analytics directly on Lakehouse data.

**Features:** high-performance SQL on Delta tables, BI connectivity (Power BI, Tableau, Looker), concurrent users and workloads, built-in caching, automatic scaling, query monitoring and secure data access.

## Warehouse Types

| Type | Characteristics | Best for |
|---|---|---|
| **Serverless** | Fully managed, automatic scaling, fast startup, pay for usage | BI and analytics workloads |
| **Pro** | Photon engine, advanced SQL support, better performance | Enterprise reporting, large-scale SQL |
| **Classic** | Customer-managed clusters, manual configuration, more control | Custom workloads, specific performance needs |

## Sizing and Scaling
Performance depends on warehouse size, number of clusters, query complexity, data volume and concurrency.

| Option | What it does | Example |
|---|---|---|
| Sizing | Sets compute power | Small (few users, simple queries), Medium (moderate analytics), Large (heavy reporting, large datasets) |
| Vertical scaling | Bigger warehouse, more CPU and memory | Small → Medium → Large |
| Horizontal scaling | More clusters for concurrent queries | 1 cluster → 5 clusters |
| Auto scaling | Adjusts resources to the workload | Cost and performance balance |

## Lakehouse Basics
- Databricks combines data engineering, analytics, machine learning and AI on Apache Spark.
- **Medallion layers:** Sources → Bronze (raw) → Silver (cleansed) → Gold (business) → BI / ML / Analytics.
- **Delta Lake** provides ACID transactions, schema enforcement, time travel and data versioning.
- The workspace holds notebooks, SQL queries, dashboards and jobs. Compute means clusters and SQL warehouses.

## SQL Editor Features
- **Query editor:** SELECT, DDL and DML statements.
- **Query history:** executed queries, execution time, user and status.
- **Visualizations:** tables, charts and graphs.
- **Query parameters:** dynamic, reusable queries for interactive dashboards.
```sql
SELECT *
FROM Sales
WHERE Country = {{Country}}
```
- **Query snippets:** reusable SQL blocks such as common joins, filters, date calculations and aggregations.

## Data Modeling and Loading

### Dimensional model
- **Fact tables** hold measures (sales amount, quantity, revenue).
- **Dimension tables** hold descriptions (customer, product, date, location).
- **Star schema:** a central fact table surrounded by dimensions, which gives faster analytics and simpler, BI-friendly queries.

### Streaming tables
Process continuously arriving data (Kafka, cloud storage, Event Hubs) with incremental processing and automatic updates. Used for real-time analytics, event processing and IoT.

### Full vs incremental load

| Load | Behavior |
|---|---|
| Full | Reloads the entire dataset |
| Incremental | Loads only new, updated or deleted records, so it is faster, cheaper and more scalable |

### Slowly changing dimensions
- **SCD Type 1** overwrites the old value. For example, a customer city changes from Mumbai to Delhi and the old value is removed.

## Pipelines: DLT and Auto CDC
- **Auto CDC** processes inserts, updates and deletes from source systems automatically. It simplifies ETL, tracks changes and works with streaming tables and Delta Live Tables.
- **Delta Live Tables (DLT):** declarative pipelines with automatic dependency management and data quality checks, flowing Source → Bronze → Silver → Gold.
- **Expectations** enforce data quality rules, for example `Customer_ID` must not be NULL.
- **Automatic monitoring** tracks pipeline status, data quality and errors.

## Performance
- **Query profiling:** shows execution time, query plan, bottlenecks and resource usage, which helps tune joins, filters and aggregations.
- **Result cache:** stores query output.
- **Disk cache:** stores frequently accessed data.
- Caching means faster responses, less computation and lower cost.

## Automation
- **Query scheduling:** run queries on a frequency, start time and time zone (daily reports, hourly refreshes, weekly analytics).
- **Alerts:** notify users when a threshold is crossed or results change, for example "if Sales < 10000, send a notification". Channels include email, webhooks and applications.
- **Jobs (ETL orchestration):** Create job → Add tasks → Define dependencies → Configure schedule → Run → Monitor. Task types are notebook, SQL, Python and Spark.

## AI Chatbot
The Databricks AI assistant lets users ask questions in plain language (for example "Show total sales by region") and converts them into SQL. It uses generative AI, natural language processing and LLM-based assistance.

**Benefits:** faster analytics, less dependence on SQL skills and easier data exploration.
