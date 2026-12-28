# ProductPulse AI - RAG Pipeline

## Step 6: Build Silver Document Chunks

**Notebook:** `02_build_silver_chunks.py`

This notebook implements the Silver layer of the Medallion Architecture, specifically for the RAG pipeline.

### 1. Purpose of This Notebook

The Bronze layer contains data from three different sources:

- Customer reviews
- Support tickets
- Internal PDF documents

Each source has a different structure. This notebook converts them into a common structure called **Silver Document Chunks**.

### 2. Import PySpark Functions

```python
from pyspark.sql import functions as F
import re
```

| Library | Purpose |
|---|---|
| `pyspark.sql.functions` | Provides Spark SQL functions for data transformations. |
| `F` | Short alias for functions such as `F.col()`, `F.lit()`, and `F.sha2()`. |
| `re` | Python regular expression module used for catalog/schema validation. |

### 3. Widgets and Environment Configuration

```python
dbutils.widgets.text("catalog", "adidas_retail_ai_dev", "Unity Catalog catalog")
dbutils.widgets.text("schema", "productpulse", "Unity Catalog schema")

catalog = dbutils.widgets.get("catalog").strip()
schema = dbutils.widgets.get("schema").strip()
```

**What are Widgets?**

Widgets allow us to pass parameters to a Databricks notebook.

| Environment | Catalog | Schema |
|---|---|---|
| Dev | adidas_retail_ai_dev | productpulse |
| Prod | adidas_retail_ai_prod | productpulse |

The `.strip()` method removes unnecessary whitespace.

**Validate Catalog and Schema**

```python
identifier_pattern = r"^[A-Za-z0-9_]+$"

if not re.fullmatch(identifier_pattern, catalog):
    raise ValueError(f"Invalid catalog name: {catalog}")
```

This checks whether the catalog name contains only letters, numbers, and underscores. The same validation is applied to the schema.

**Select the Catalog and Schema**

```python
spark.sql(f"USE CATALOG `{catalog}`")
spark.sql(f"USE SCHEMA `{schema}`")
```

This tells Spark which Unity Catalog catalog and schema to use. After this, table references such as `bronze_reviews` resolve inside the selected schema.

### 4. Transform Customer Reviews

```python
reviews = spark.table("bronze_reviews").select(
    F.sha2(
        F.concat_ws(
            "||",
            F.lit("review"),
            F.col("review_id"),
            F.lit("0")
        ),
        256
    ).substr(1, 24).alias("chunk_id")
)
```

**Understanding the Chunk ID:**

- `F.lit("review")`: Adds the source type.
- `F.col("review_id")`: Reads the review ID.
- `F.lit("0")`: Indicates the first chunk.
- `F.concat_ws("||", ...)`: Combines these values.
- `F.sha2(..., 256)`: Generates a SHA-256 hash.
- `.substr(1, 24)`: Keeps the first 24 characters.

**Why do we need this?**

A stable chunk ID helps identify the same review chunk when processing data again.

**Required Columns:**

| Column | Purpose |
|---|---|
| `source_id` | Original review ID |
| `source_type` | Identifies the source as a review |
| `product_id` | Associated product |
| `event_date` | Review date |
| `chunk_position` | Position of the chunk |
| `title` | Review title |
| `chunk_text` | Actual review content |

**Store Metadata**

```python
F.to_json(
    F.struct(
        "rating",
        "sentiment",
        "issue_tag",
        "channel",
        "locale",
        "market",
        "verified_purchase"
    )
).alias("metadata_json")
```

Two important functions:

- `F.struct()`: Groups multiple columns into a structured object.
- `F.to_json()`: Converts that structure into a JSON string.

Example:

```json
{
  "rating": 2,
  "sentiment": "negative",
  "issue_tag": "size_issue",
  "market": "India"
}
```

This metadata helps the RAG system understand the context of a review.

### 5. Transform Support Tickets

```python
tickets = spark.table("bronze_support_tickets").select(...)
```

This performs almost the same operation as reviews, but reads the support tickets table.

**Important Differences:**

```python
F.lit("support_ticket").alias("source_type")
```

Identifies the source as a support ticket.

```python
F.concat(
    F.lit("Support ticket: "),
    F.col("reason")
).alias("title")
```

Combines a fixed prefix with the ticket reason.

Example:

`Support ticket: Product sizing issue`

It makes the title more descriptive and helps retrieval identify the topic.

**Ticket Metadata Includes:**

- `order_id`
- `reason`
- `status`
- `priority`
- `channel`
- `customer_segment`

The actual ticket description is stored in `chunk_text`.

### 6. Transform PDF Documents into Chunks

This is one of the most important parts of the RAG pipeline.

Reviews and support tickets are usually short. PDFs can contain thousands of characters, so they need to be divided into smaller sections.

**Step 1: Define Chunk Size**

```python
pdf_chunk_size = 900
```

Each PDF chunk contains up to 900 characters.

**Step 2: Read PDF Text from Bronze**

```python
docs_base = (
    spark.table("bronze_knowledge_docs")
    .where(F.length(F.coalesce(F.col("body"), F.lit(""))) > 0)
)
```

- `spark.table()`: Reads the Bronze knowledge documents.
- `F.coalesce()`: Replaces null body values with an empty string.
- `F.length()`: Calculates text length.
- `.where()`: Removes empty documents.

**Step 3: Calculate Chunk Positions**

```python
F.explode(
    F.sequence(
        F.lit(0),
        F.floor(
            (F.length("body") - F.lit(1)) / F.lit(pdf_chunk_size)
        ).cast("int")
    )
)
```

| Function | Purpose |
|---|---|
| `F.length()` | Calculates document text length |
| `F.floor()` | Rounds down the calculated number |
| `F.sequence()` | Generates a sequence of integers |
| `F.explode()` | Converts array elements into separate rows |

Example:

Suppose a PDF contains 2,500 characters.

With a chunk size of 900:

- Chunk 0: Characters 1–900
- Chunk 1: Characters 901–1,800
- Chunk 2: Characters 1,801–2,500

The last chunk contains the remaining 700 characters.

The resulting positions are:

```text
0
1
2
```

`F.explode()` creates a separate row for each position.

**Step 4: Generate PDF Chunk IDs**

```python
F.sha2(
    F.concat_ws(
        "||",
        F.col("source_type"),
        F.col("doc_id"),
        F.col("chunk_position")
    ),
    256
).substr(1, 24).alias("chunk_id")
```

This generates a unique, deterministic ID for each PDF chunk.

Example:

```text
policy || DOC101 || 0
policy || DOC101 || 1
policy || DOC101 || 2
```

Each chunk gets a different ID.

**Step 5: Extract Actual PDF Text**

```python
F.substring(
    F.col("body"),
    (F.col("chunk_position") * F.lit(pdf_chunk_size)) + F.lit(1),
    pdf_chunk_size
).alias("chunk_text")
```

`F.substring()` extracts the text for the corresponding chunk.

- Chunk position 0 starts at character 1.
- Chunk position 1 starts at character 901.
- Chunk position 2 starts at character 1801.

**Note:** This is character-based chunking, not word-based or semantic chunking. It can split a sentence between chunks.

### 7. Combine All Three Sources

```python
chunks = reviews.unionByName(tickets).unionByName(docs)
```

This is an important Silver-layer operation.

`unionByName()` combines DataFrames by matching their column names instead of relying on column positions.

Your three sources now have the same schema:

| Column | Purpose |
|---|---|
| `chunk_id` | Unique chunk identifier |
| `source_id` | Original record ID |
| `source_type` | Review, support ticket, or PDF |
| `product_id` | Associated product |
| `event_date` | Source event date |
| `chunk_position` | Chunk sequence |
| `title` | Document title |
| `chunk_text` | Actual text |
| `metadata_json` | Additional metadata |
| `updated_at` | Processing timestamp |

This creates one unified RAG corpus.

### 8. Save Data into the Silver Table

```python
chunks.write.mode("overwrite").saveAsTable(
    "silver_document_chunks"
)

print(f"Silver chunk build complete: {chunks.count()} chunks")
```

**Breakdown:**

- `chunks.write`: Starts the write operation.
- `.mode("overwrite")`: Replaces existing table data.
- `.saveAsTable()`: Saves the DataFrame as a Delta table.
- `count()`: Calculates the number of generated chunks.

---

## Step 7: Generate Embeddings and Sync to Lakebase

**Notebook:** `03_embed_and_sync_lakebase.py`

This notebook performs two important operations:

1. Generates vector embeddings from Silver document chunks using a Databricks embedding model.
2. Stores those embeddings in Lakebase so the AI agent can retrieve relevant information using vector similarity search.

### 1. Import Required Libraries

```python
import json
import os
import sys
from pathlib import Path
```

| Library | Purpose |
|---|---|
| `json` | Converts JSON strings into Python dictionaries |
| `os` | Reads and sets environment variables |
| `sys` | Manages Python module import paths |
| `Path` | Locates project directories and source code |
| `re` | Validates catalog and schema names |

### 2. Widgets and Configuration

```python
catalog = dbutils.widgets.get("catalog").strip()
schema = dbutils.widgets.get("schema").strip()
embedding_model = dbutils.widgets.get("embedding_model").strip()
```

These read the values passed into the notebook.

**Development:**

```text
catalog = adidas_retail_ai_dev
schema = productpulse
```

**Production:**

```text
catalog = adidas_retail_ai_prod
schema = productpulse
```

This allows the same notebook to work in both environments.

### 3. Environment Variables

```python
os.environ[env_name] = widget_value
```

Your reusable Python package `productpulse.lakebase` reads its connection configuration from environment variables.

| Environment Variable | Purpose |
|---|---|
| `PGHOST` | Lakebase hostname |
| `PGPORT` | PostgreSQL port |
| `PGDATABASE` | Database name |
| `PGUSER` | Database username |
| `PGPASSWORD` | Password or authentication token |
| `PGSSLMODE` | SSL connection mode |
| `PRODUCTPULSE_EMBEDDING_MODEL` | Embedding model endpoint |

This makes the same Python package reusable in Databricks notebooks, Databricks Apps, and local development.

### 4. Locate the Python Package

```python
for candidate in [Path.cwd(), Path.cwd().parent]:
    if (candidate / "src" / "productpulse").exists():
        sys.path.insert(0, str(candidate / "src"))
        break
```

**Project Structure:**

```text
productpulse-ai/
│
├── notebooks/
│   └── 03_embed_and_sync_lakebase.py
│
└── src/
    └── productpulse/
        ├── lakebase.py
        ├── retrieval.py
        ├── agent.py
        └── databricks_models.py
```

This code searches the current directory and its parent directory to locate `src/productpulse`.

`sys.path.insert()` makes the package importable.

**Import Reusable Functions**

```python
from productpulse.lakebase import (
    connect,
    init_lakebase_schema,
    upsert_chunks
)
```

- `connect`: Establishes a connection to Lakebase.
- `init_lakebase_schema`: Creates or prepares the required Lakebase database schema.
- `upsert_chunks`: Inserts new chunks or updates existing chunks.

### 5. Select the Unity Catalog Environment

```python
spark.sql(f"USE CATALOG `{catalog}`")
spark.sql(f"USE SCHEMA `{schema}`")
```

Selects the correct environment before reading the Silver table.

### 6. Read Silver Document Chunks

```python
chunks_df = spark.table("silver_document_chunks").orderBy(
    "event_date",
    "source_type",
    "source_id",
    "chunk_position"
)
```

Reads the unified RAG chunks generated by the previous notebook.

It sorts them using:

1. Event date
2. Source type
3. Source ID
4. Chunk position

Then:

```python
chunk_count = chunks_df.count()
```

Counts the available chunks.

If no chunks exist, the notebook stops:

```python
if chunk_count == 0:
    raise RuntimeError(
        "No rows found in silver_document_chunks."
    )
```

### 7. Create a Temporary View

```python
chunks_df.createOrReplaceTempView(
    "productpulse_chunks_to_embed"
)
```

Creates a temporary SQL view from the Spark DataFrame.

This allows us to query the Silver chunks using Spark SQL.

### 8. Generate Embeddings Using `ai_query()`

This is the most important part of the notebook.

```sql
CAST(
    ai_query('embedding_model', chunk_text)
    AS ARRAY<FLOAT>
) AS embedding
```

**What happens here?**

1. Takes the text from `chunk_text`.
2. Sends the text to the configured Databricks embedding model.
3. Receives a numerical vector.
4. Stores that vector in the embedding column.

**Example:**

Original text:

```text
These shoes are uncomfortable
```

Embedding model:

```text
databricks-qwen3-embedding-0-6b
```

Numerical vector:

```text
[0.21, 0.45, 0.78, 0.12, ...]
```

**SQL Statement:**

```sql
CREATE OR REPLACE TABLE silver_document_embeddings AS
SELECT
    chunk_id,
    source_id,
    source_type,
    product_id,
    event_date,
    chunk_position,
    title,
    chunk_text,
    COALESCE(metadata_json, '{}') AS metadata_json,
    CAST(ai_query('embedding_model', chunk_text) AS ARRAY<FLOAT>) AS embedding,
    current_timestamp() AS embedded_at
FROM productpulse_chunks_to_embed
```

The actual code substitutes the configured model name for `embedding_model`.

- `COALESCE()`: Ensures null metadata is replaced with an empty JSON object.
- `current_timestamp()`: Records when the embedding was generated.

The output is saved in:

```text
silver_document_embeddings
```

### 9. Collect Embeddings from Delta

```python
embedded_rows = [
    row.asDict()
    for row in spark.table("silver_document_embeddings")
    .orderBy("event_date", "source_type", "source_id", "chunk_position")
    .collect()
]
```

This reads the generated embeddings and collects them to the Spark driver.

`row.asDict()` converts each Spark Row into a Python dictionary.

**Why?**

Because the Lakebase Python functions accept Python records for database insertion.

**Note:** Collecting all rows on the driver is suitable for the current demo-sized dataset. For larger production datasets, use batched or distributed writes to avoid driver memory limitations.

### 10. Prepare Records for Lakebase

```python
lakebase_chunks.append(
    {
        "chunk_id": row["chunk_id"],
        "source_id": row["source_id"],
        "source_type": row["source_type"],
        "product_id": row.get("product_id"),
        "event_date": str(row["event_date"]),
        "chunk_position": row["chunk_position"],
        "title": row["title"],
        "chunk_text": row["chunk_text"],
        "metadata": json.loads(row.get("metadata_json") or "{}"),
    }
)
```

This converts the Spark data into the format expected by your Lakebase functions.

**Important Difference:**

- In Delta, `metadata_json` is stored as a JSON string.
- In Lakebase, `metadata` is stored as JSONB, so `json.loads()` converts it into a Python dictionary for insertion.

### 11. Connect to Lakebase and Upsert

```python
with connect() as conn:
    init_lakebase_schema(
        conn,
        embedding_dimensions=len(embedded_rows[0]["embedding"])
    )

    inserted = upsert_chunks(
        conn,
        lakebase_chunks,
        [row["embedding"] for row in embedded_rows]
    )
```

This is the final step.

**1. Connect**

Establishes a PostgreSQL-compatible connection to Lakebase.

**2. Initialize Schema**

Prepares the Lakebase tables and vector column.

**3. Detect Embedding Dimensions**

```python
len(embedded_rows[0]["embedding"])
```

Gets the number of values in the first embedding vector.

**4. Upsert Chunks**

Upsert means:

- Insert a new chunk if it doesn't exist.
- Update the existing chunk if it already exists.

This is useful for rerunning the embedding sync without creating duplicate chunk records, assuming `upsert_chunks` uses `chunk_id` as its conflict key.

---

## 8. What is Semantic Search?

Semantic Search is a search technique that understands the meaning and context of a query, rather than matching only exact keywords.

### Example

Suppose a customer asks:

```text
These shoes hurt my feet.
```

A traditional keyword search might look for the exact word `hurt`.

Semantic search can also find related reviews such as:

- Shoes are uncomfortable.
- Experiencing foot pain while walking.
- The footwear causes discomfort.

Even though the wording is different, the meaning is similar.

### How It Works in ProductPulse AI

1. Customer enters a question.
2. The embedding model converts the question into a numerical vector.
3. Lakebase stores and searches the document vectors.
4. Vector similarity search retrieves relevant document chunks.
5. The retrieved information is provided to the LLM.
6. The LLM generates a grounded answer using the retrieved context.

**Overall RAG Flow:**

```text
Bronze Data
    |
    v
Silver Document Chunks
    |
    v
Generate Vector Embeddings
    |
    v
Silver Document Embeddings
    |
    v
Sync Embeddings to Lakebase
    |
    v
Semantic Search / Vector Retrieval
    |
    v
Retrieve Relevant Context
    |
    v
LLM Generates Grounded Answer
```

