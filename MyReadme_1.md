# Project 2: Retail Intelligence Copilot

**Project Name:** ProductPulse AI

## 1. Project Overview

ProductPulse AI is a Retail Intelligence Copilot built using Databricks, Lakehouse Architecture, Lakebase PostgreSQL, RAG, and Streamlit.

The project helps analyze retail data such as customer reviews, support tickets, product returns, and product-related documents using an AI agent.

## 2. Important Concepts

### Is the Gold Layer Mandatory?

No. The Gold layer is optional and depends on business requirements.

In one production banking architecture I learned about, the organization maintained only Bronze and Silver layers. Silver acted as a reusable, trusted data layer, and different teams consumed it for reporting and ad hoc analytics.

Gold was unnecessary because there was no specific requirement for a dedicated serving layer.

We introduced Gold in ProductPulse AI because we needed pre-aggregated metrics for structured analytics through the AI agent.

### What is Lakebase Vector?

Lakebase Vector refers to using Databricks Lakebase PostgreSQL with the pgvector extension to store and search vector embeddings.

It allows us to:
- Store numerical representations of text.
- Perform vector similarity searches.
- Retrieve relevant information based on semantic similarity rather than only exact keyword matching.

In ProductPulse AI, Lakebase is used as the vector storage and retrieval layer for RAG.

### What is RAG?

RAG stands for **Retrieval-Augmented Generation**.

RAG is an AI technique in which an LLM retrieves relevant information from an external knowledge source before generating an answer.

Instead of asking an AI model to answer only from its existing knowledge, we first retrieve relevant information from our own data and provide it to the model as context.

## 3. Project Implementation Steps

### Step 1: Analyze the README and Project Requirements

- Read the README.
- Understand the project requirements and architecture.
- Identify the required technologies and dependencies.

**requirements.txt**

```txt
databricks-sdk>=0.89.0
databricks-sql-connector>=4.0.0
pg8000>=1.31.0
pandas>=2.2.0
streamlit>=1.37.0
python-dotenv>=1.0.1
pypdf>=4.3.0
```

### Step 2: Configure Databricks Authentication

Login to Databricks or check the existing authentication profiles.

```bash
databricks auth profiles
```

### Step 3: Validate and Deploy the Bundle

Validate the Databricks Asset Bundle:

```bash
databricks bundle validate
```

Deploy the project:

```bash
databricks bundle deploy
```

After successful deployment:

1. Open Databricks.
2. Navigate to Jobs & Pipelines.
3. Find **ProductPulse AI UC Setup**.
4. Run the first setup pipeline.

#### Notebook: `00_setup_unity_catalog.py`

This notebook creates the Catalog, Schema, Volume, and Delta tables.

**What this notebook does:**

1. Creates widgets to accept catalog and schema names.
2. Creates the Unity Catalog.

   - Development: `adidas_retail_ai_dev`
   - Production: `adidas_retail_ai_prod`

3. Creates the schema: `productpulse`.
4. Creates the Unity Catalog Volume: `raw_data`.
5. Creates Bronze tables:
   - `bronze_products`
   - `bronze_reviews`
   - `bronze_support_tickets`
   - `bronze_orders`
   - `bronze_returns`
   - `bronze_inventory_snapshots`
   - `bronze_knowledge_docs`

6. Creates Silver tables:
   - `silver_document_chunks`
   - `silver_document_embeddings`

7. Creates Gold tables:
   - `gold_product_daily`
   - `gold_issue_daily`

8. Uses `IF NOT EXISTS` to allow safe reruns without recreating existing tables.

### Step 4: Import Raw Data into Unity Catalog Volume

To copy files and subfolders from your local machine into a Databricks Unity Catalog Volume, use:

```bash
databricks fs cp -r data/raw dbfs:/Volumes/adidas_retail_ai_dev/productpulse/raw_data/raw --overwrite
```

**Command Breakdown:**

| Command | Purpose |
|---|---|
| `databricks fs cp` | Copies files using Databricks CLI |
| `-r` | Copies directories recursively, including files and subdirectories |
| `data/raw` | Source folder on your local machine |
| `dbfs:/Volumes/...` | Destination Unity Catalog Volume path |
| `--overwrite` | Overwrites existing files with the same names |

#### Alternative: Databricks Auto Loader

Instead of manually copying the entire `data/raw` folder every time, we can use Databricks Auto Loader to ingest new files for specific dates or at regular intervals.

**Example folder structure:**

```text
/Volumes/adidas_retail_ai_dev/productpulse/raw_data/
│
├── 2026-12-26/
│   ├── orders.csv
│   └── reviews.jsonl
│
├── 2026-12-27/
│   ├── orders.csv
│   └── reviews.jsonl
│
└── 2026-12-28/
    ├── orders.csv
    └── reviews.jsonl
```

**Auto Loader Example:**

```python
df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("cloudFiles.schemaLocation", schema_location)
    .load(source_path)
)
```

Write incoming data into a Bronze Delta table:

```python
query = (
    df.writeStream
    .format("delta")
    .option("checkpointLocation", checkpoint_location)
    .trigger(availableNow=True)
    .toTable("bronze_orders")
)

query.awaitTermination()
```

**How Auto Loader Works:**

1. New dated files arrive.
2. Auto Loader discovers newly arriving files.
3. It processes the new files.
4. The incoming records are ingested into the Bronze Delta table.

**Important Concepts:**

- Incremental Ingestion: Processes newly discovered files.
- Schema Evolution: Handles supported schema changes.
- Checkpoint: Tracks streaming progress.
- Schema Location: Stores inferred schema information.
- AvailableNow: Processes available files and stops after catching up.

### Step 5: Create and Configure Lakebase

Lakebase PostgreSQL is used for the AI-related RAG pipeline, vector storage, and conversation memory.

**Steps to create Lakebase:**

1. Navigate to the Compute option in Databricks.
2. Open Lakebase.
3. Create a new Lakebase project.
4. Create branches for the project.
5. Configure the PostgreSQL database.
6. Create the required tables.

**Lakebase Features:**

- Create and manage projects.
- Create and manage branches.
- Create PostgreSQL tables.
- Execute SQL queries using SQL Editor.
- Monitor database performance.
- View project and database information.
- Implement database integrations and REST API functionality.

In ProductPulse AI, Lakebase stores document embeddings for RAG retrieval and conversation memory for the AI agent.

