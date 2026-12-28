# ProductPulse AI - Gold Metrics, Pipeline Execution and Data Verification

## Step 8: Build Gold Product and Issue Metrics

**Notebook:** `04_build_gold_metrics.py`

**Purpose:** Build Gold-layer analytical tables by aggregating structured Bronze data using PySpark.

### What This Notebook Does

**1. Environment Configuration**
- Reads catalog and schema through Databricks widgets.
- Selects the appropriate Unity Catalog environment.

**2. Read Bronze Tables**

Reads the following tables:
- Products
- Reviews
- Support Tickets
- Orders
- Returns
- Inventory Snapshots

**3. Daily Aggregations**
- Calculates daily review counts and average ratings.
- Calculates support ticket counts.
- Calculates order counts and units sold.
- Calculates return counts and return rates.
- Calculates inventory availability.

**4. Window Functions**
- Uses `row_number()` to identify the most common issue for each product per day.

**5. Build Gold Product Metrics**
- Combines multiple datasets using joins.
- Calculates product-level business metrics.
- Creates `gold_product_daily`.

**6. Build Gold Issue Metrics**
- Combines review issues, ticket reasons, and return reasons.
- Aggregates issue counts and negative feedback.
- Creates `gold_issue_daily`.

**7. Save Gold Tables**
- Uses Delta format.
- Uses overwrite mode to rebuild the tables.

### Output Tables

| Gold Table | Purpose |
|---|---|
| `gold_product_daily` | Daily product performance, sales, returns, and inventory metrics. |
| `gold_issue_daily` | Daily product issue counts and negative feedback metrics. |

---

## Step 9: Manual AI Agent Testing

**Notebook:** `05_manual_agent_demo.py`

This is not the actual Streamlit application. It is an optional notebook used to test the AI agent before using the application.

### Purpose of This Notebook

**1. Configure Credentials**
- Lakebase connection details.
- Embedding model endpoint.
- LLM chat endpoint.

**2. Set Environment Variables**
- Passes notebook widget values to the reusable Python package.

**3. Import Agent Functions**

```python
from productpulse.agent import answer_question
from productpulse.lakebase import connect
```

- `answer_question()` from `productpulse.agent`.
- `connect()` from `productpulse.lakebase`.

**4. Execute a Test Question**

Tests a predefined business question:

```text
Why are customers returning RUN-ULTRA-01,
and what should support agents do next?
```

**5. Test Agent Capabilities**
- Conversation memory.
- RAG retrieval.
- SQL metrics, when configured.
- LLM answer generation.

**6. Display Results**
- Prints the generated answer.
- Displays retrieved evidence.

---

## Step 10: Configure Lakebase Connection and Run Databricks Workflow

### Step 1: Get Lakebase Connection Details

1. Open your Databricks workspace.
2. Navigate to Lakebase Postgres.
3. Open your ProductPulse AI Lakebase project.
4. Select the required branch, such as Production or Dev.
5. Click **Connect**.
6. Select the database `databricks_postgres`.
7. Select your database role.
8. Under **Parameters only**, view the connection details.

The connection details include:

| Parameter | Description |
|---|---|
| `PGHOST` | Lakebase hostname |
| `PGDATABASE` | Database name |
| `PGUSER` | Database username |
| `PGPASSWORD` | Authentication token |
| `PGSSLMODE` | SSL connection mode |
| `PGPORT` | PostgreSQL port, generally 5432 |

**Important:** The connection details shown in sample screenshots are for demonstration only. Do not reuse them as your actual project credentials.

### Step 2: Copy the Authentication Token

1. In the Lakebase connection window, click **Copy OAuth token**.
2. This copies the authentication token.
3. Use this token as the `pg_password` value when configuring the Databricks job.

**Security Note:**
- The OAuth token is temporary and expires after a limited period.
- Generate a fresh token when required.
- Never commit it to GitHub or share it publicly.

### Step 3: Open Jobs & Pipelines

1. Navigate to **Jobs & Pipelines** in your Databricks workspace.
2. Open **ProductPulse AI Daily Pipeline**.
3. You will see the configured pipeline and its tasks.
4. The scheduled pipeline may be paused by default.

### Step 4: Run with Different Settings

1. Click the dropdown arrow beside **Run now**.
2. Select **Run now with different settings**.
3. Review the job parameters.

### Step 5: Configure Job Parameters

Provide the Lakebase connection details in the corresponding parameters.

| Job Parameter | Value |
|---|---|
| `pg_host` | Your actual PGHOST |
| `pg_port` | 5432 |
| `pg_database` | databricks_postgres |
| `pg_user` | Your actual PGUSER |
| `pg_password` | Copied OAuth authentication token |
| `pg_sslmode` | require |
| `embedding_model` | databricks-qwen3-embedding-0-6b |

Also verify that the catalog and schema parameters are configured for the intended environment.

### Step 6: Execute the Pipeline

1. Verify all required parameters.
2. Click **Run now**.
3. Monitor the execution under the **Runs** tab.
4. Check the status of each task.

Your pipeline contains these tasks:

- `ingest_raw_to_bronze`
- `build_silver_chunks`
- `build_gold_metrics`
- `embed_and_sync_lakebase`

### Step 7: Verify Execution

Check that all tasks complete successfully.

In particular, verify that:

- Bronze tables contain ingested data.
- Silver document chunks are generated.
- Gold metrics tables are populated.
- Embeddings are generated.
- Chunks are successfully synchronized to Lakebase.

**Expected Result:** Your ProductPulse AI data pipeline completes execution, and the Lakebase vector store is populated with the document chunks and embeddings required for RAG retrieval.

---

## Step 11: Verify Data in Unity Catalog

After the pipeline completes successfully, verify that the data has been populated in Unity Catalog.

### Steps

1. Open **Catalog** in your Databricks workspace.
2. Select your project catalog:
   - `adidas_retail_ai_dev` for Development.
   - `adidas_retail_ai_prod` for Production.
3. Open the `productpulse` schema.
4. Select any table, such as:
   - `bronze_orders`
   - `bronze_reviews`
   - `silver_document_chunks`
   - `gold_product_daily`
   - `gold_issue_daily`
5. Open the table and select the **Sample Data** or preview option.
6. Connect to an available SQL Warehouse if prompted.
7. View the table records to verify that your pipeline has successfully populated the data.

---

## Step 12: Deploy the Streamlit Application

Once you deploy the Streamlit application, the AI agent becomes accessible through the application interface.

**Important:** The agent logic already exists in your project. Deploying the Streamlit app makes it available for users to interact with.

### Overall Application Flow

**1. Data Engineering Pipeline**

```text
Bronze → Silver → Gold
```

**2. Embeddings and Lakebase**

```text
Vector Embeddings + pgvector
```

**3. Deploy Streamlit Application**

```text
Databricks Apps
```

**4. AI Agent**

```text
Agent Logic · SQL · RAG · Memory · LLM
```

**5. User Asks a Question**

The agent processes the question and provides an intelligent answer with supporting evidence.

### Final Workflow

```text
Data Sources
     |
     v
Bronze → Silver → Gold
     |
     v
Embeddings → Lakebase
     |
     v
Databricks Streamlit App
     |
     v
AI Agent
     |
     v
SQL / RAG / Memory / Hybrid
     |
     v
Intelligent Answer with Evidence
```

