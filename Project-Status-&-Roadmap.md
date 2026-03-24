🛠️ Project Status & Roadmap

🚀 Project Overview

Project: e2e-Data
Goal: Simplify data pipeline creation, management, and monitoring, enabling both technical and non-technical users to automate data workflows without heavy coding.


In Summary, this platform allows you to:

1. Create and manage data pipelines visually using [DLT (Data Load Tool)](https://dlthub.com/)

2. Monitor pipeline runs in real time

3. Deploy locally or on the cloud

4. Version Pipeline


<br><br>

***


✅ Phase/MVP 1: Foundation (Completed)

Status: 🟢 Completed – Oct 2025

Key Achievements and Features:

* Design/Create pipelines through a low/no-code
* Query ingested data on [DuckDB](https://www.linkedin.com/company/duckdb/) with an AI Agent with a full SQL editor
* Schedule pipeline
* Pipelines versioning (to support safe iteration/rollback in the future)
* Monitor pipeline run
* App-level DuckDB lock management for safe concurrency


<br><br>

***

✅ Phase/MVP 2: Secure connection external data source & Pipeline extension (In Progress)

Status: 🟢 Completed - Jan 2026

Focus Areas:

* Environment variables encryption for handling Database and API credentials
* API Catalog
* Database Catalog (SQL Datavases)
* Code node type for using on diagram design (to allow 100% coding node type for data sourcing in the diagram)
* Script to diagram conversion
* ~~Pipeline merging~~ (This will be part of multi-pipelines orchestration and interconnection implementation phase)
* SQL DB node type as pipeline destination
* ~~Connection Node type to leverage connection string kind of connectivity~~ (Moved to MVP3)
* POC (initial implementation) of AI Agent to talk about Diagram (e.g. diagram drafting)


<br><br>

***

🚧 Phase/MVP3 3: Code management & Running expansion (In Progress)

Status: 🔵 Planned – Target: Apr 2026

Focus Areas:
* ~Connection Node type to leverage connection string kind of connectivity~ (This was replaced on MVP2 with Secret manager)
1. ✅ New transformations type via point and Click/UI (e.g. Aggregation)
3. Schedule/Run for fetching a defined amount of Batch also specifying batch size
4. ✅ Query DB destinations after data is dumped into there, etc.
5. Expand pipeline AI Agent for talking about the logs providing insights from it
6. ~Multi SQL editor in parallel for query result comparison~
7. ✅ Logging improvements
8. ✅ Persistent logging


<br><br>

🚧 Phase 4: Multi Transformation and Destinations

Status: 🔵 Planned – Target: Jun 2026

Focus Areas:
1. Multi transformations step
2. Writing to Oracle as Destination using Polars (Pending)
3. Multi Destination
4. * Test connection of some non DB source types (e.g. API, Kafka, DLTCode - Databricks, Bigquery, etc.)
5. * Enable transformation for sources like API, Kafka, etc.
6. * User management.


<br><br>

Stay Updated

🔗 LinkedIn: [e2e-Data](https://www.linkedin.com/company/109523240/admin/page-posts/published/)