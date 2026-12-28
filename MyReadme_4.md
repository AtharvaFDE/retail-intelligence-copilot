# ProductPulse AI: Databricks Apps Deployment and Streamlit Integration

## Step 11: Databricks Application (Streamlit App)

The Streamlit application is the final application layer of ProductPulse AI. It provides a user interface where users can interact with the AI Agent.

### What happens in this stage?

1. **Prepare the Application**
   - Configure the Streamlit application.
   - Set up `app/app.py`.
   - Configure `app.yml` and application dependencies.

2. **Configure Environment Variables**
   - Lakebase connection details.
   - Embedding model endpoint.
   - LLM endpoint.
   - SQL Warehouse configuration.

3. **Connect Application with Agent**
   - Import agent logic from `productpulse.agent`.
   - Connect RAG retrieval.
   - Connect conversation memory.
   - Connect SQL metrics.

4. **Configure Databricks App**
   - Create a Databricks App.
   - Configure the application source directory.
   - Set required permissions and resources.

5. **Deploy Streamlit Application**
   - Deploy using Databricks Apps.
   - Start the application.
   - Verify deployment logs and application status.

6. **Interact with AI Agent**
   - Ask questions about products.
   - Retrieve customer feedback.
   - Analyse return reasons.
   - Check product performance.
   - Get recommendations supported by retrieved evidence.

---

## Step 12: AI Agent Routing and Tool Selection

When a user submits a question, the AI Agent determines which tools or data sources are required to answer it.

This process is called **Agent Routing or Tool Selection**.

### How Agent Routing Works

1. User submits a question.
2. AI Agent / Planner understands the question.
3. Agent selects the required tools.
4. Selected tools retrieve the necessary information.
5. LLM generates the final answer.

### Available Routes

| Route | Purpose |
|---|---|
| RAG | Retrieves reviews, tickets and PDF evidence from Lakebase vector search. |
| SQL | Retrieves business metrics from Gold tables through SQL Warehouse. |
| Memory | Retrieves previous conversation and user preferences from Lakebase. |
| Hybrid | Combines multiple sources when required. |

### Examples

| User Question | Agent Routing |
|---|---|
| Why are customers complaining about shoe quality? | RAG |
| Which product has the highest return rate? | SQL Warehouse |
| What was the product we discussed earlier? | Memory |
| Why is this product's return rate increasing, and what are customers saying? | Hybrid |

---

## Step 13: Create and Configure Databricks App

### 1. Create a Databricks App

1. Open your Databricks workspace.
2. Navigate to **Compute**.
3. Open the **Apps** tab.
4. Click **Create App**.
5. Enter your application name, for example `product-pulse-ai-userview`.
6. Select the application framework.

Available approaches:

- **Streamlit:** Python-based interactive applications.
- **Custom App:** Applications built using your preferred frontend framework and backend.

For ProductPulse AI, we selected Streamlit.

### 2. Understand Application Files

Two important files are used in the project:

| File | Responsibility |
|---|---|
| `app.yml` | Defines the command and environment configuration used to run the application. |
| `app/app.py` | Contains the actual Streamlit application code and user interface. |

You can also run the Streamlit application locally from your VS Code terminal for development and testing.

### 3. Configure app.yml

The `app.yml` file defines the command that the Databricks runtime executes to start your Streamlit application.

```yaml
command: ["streamlit", "run", "app/app.py"]

env:
  - name: "PYTHONPATH"
    value: "/app/python/source_code/src:/app/python/source_code"

  - name: "STREAMLIT_GATHER_USAGE_STATS"
    value: "false"

  - name: "PRODUCTPULSE_CATALOG"
    value: "adidas_retail_ai"

  - name: "PRODUCTPULSE_SCHEMA"
    value: "productpulse"

  - name: "PRODUCTPULSE_EMBEDDING_MODEL"
    value: "databricks-qwen3-embedding-0-6b"

  - name: "PRODUCTPULSE_LLM_ENDPOINT"
    value: "databricks-meta-llama-3-3-70b-instruct"

  - name: "DATABRICKS_SQL_HTTP_PATH"
    value: "/sql/1.0/warehouses/8487601aba8d461d"

  - name: "LAKEBASE_ENDPOINT"
    valueFrom: "postgres"
```

### 4. Understanding Environment Variables

| Variable | Purpose |
|---|---|
| `PYTHONPATH` | Defines Python import paths so the application can access the reusable `productpulse` package. |
| `STREAMLIT_GATHER_USAGE_STATS` | Controls Streamlit usage statistics collection. |
| `PRODUCTPULSE_CATALOG` | Unity Catalog catalog used by the application. |
| `PRODUCTPULSE_SCHEMA` | Schema used by the application. |
| `PRODUCTPULSE_EMBEDDING_MODEL` | Embedding model used to convert questions into numerical vectors for semantic search. |
| `PRODUCTPULSE_LLM_ENDPOINT` | Chat model endpoint used to generate the final answer. |
| `DATABRICKS_SQL_HTTP_PATH` | Identifies the SQL Warehouse used for structured analytical queries. |
| `LAKEBASE_ENDPOINT` | References the Lakebase resource attached to the application. |

For your Dev/Prod setup, the catalog and schema values should match the selected environment.

### 5. Get SQL Warehouse HTTP Path

1. Open Databricks.
2. Navigate to **SQL Warehouses**.
3. Select your SQL Warehouse.
4. Open **Connection details**.
5. Copy the HTTP Path.
6. Add it to `DATABRICKS_SQL_HTTP_PATH`.

The agent uses this SQL Warehouse to execute structured analytical queries against Gold tables.

---

## Step 14: Configure Lakebase Resource in Databricks Apps

Databricks Apps provides a Settings section where you can attach a Lakebase PostgreSQL database directly to your application.

The advantage is that you don't need to manually enter or hardcode database passwords in your `app.yml` file.

### 1. Open Databricks App Settings

1. Open your Databricks workspace.
2. Navigate to **Compute → Apps**.
3. Select your ProductPulse AI application.
4. Open the **Settings** tab.

Configuration sections include:

- General
- Resources
- User authorization
- Compute
- App telemetry

### 2. Add a Lakebase Resource

1. Navigate to the Resources section.
2. Click **Add resource**.
3. Select **Database** as the resource type.
4. Select your Lakebase project.
5. Select the required branch, such as production or dev.
6. Select the database, such as `databricks_postgres`.
7. Configure the required permission, such as **Can connect and create**.
8. Enter a Resource key.

### 3. Configure the Resource Key

The Resource key connects the Lakebase resource configured in Databricks Apps with your application configuration.

For example, suppose you enter:

`postgres_rsc`

as the Resource key in Databricks Apps.

You must use exactly the same value in your VS Code project's `app.yml`:

```yaml
- name: "LAKEBASE_ENDPOINT"
  valueFrom: "postgres_rsc"
```

**Important:** The resource key must match exactly in both places.

| Location | Value |
|---|---|
| Databricks Apps → Settings → Resources → Resource key | `postgres_rsc` |
| VS Code → app.yml → valueFrom | `postgres_rsc` |

If you use `postgres` in one place and `postgres_rsc` in the other, the resource reference will not match.

### 4. Save Resource Configuration

1. Verify the selected Lakebase project.
2. Verify the branch and database.
3. Verify the permission.
4. Verify the Resource key.
5. Click **Save**.

### 5. How Does Authentication Work?

The connection process:

1. Attach the Lakebase database through Databricks Apps Settings.
2. Configure its Resource key.
3. Reference the key using `valueFrom` in `app.yml`.
4. Databricks makes the configured resource available to the application.
5. Your application uses the supported authentication mechanism to establish the PostgreSQL connection.

**Important distinction:** The resource key provides the resource configuration. It is not a password or authentication token. Your application still needs the appropriate connection logic and permissions.

---

## Step 15: Configure Application Source and Deploy

### 1. Configure Application Source

When creating the Databricks App:

1. Configure the required Git and application settings if using a Git-based source.
2. Configure application resources.
3. Attach the required Lakebase resource.
4. For the initial deployment, select the existing project folder uploaded to the Databricks Workspace as the application source.
5. Make sure the selected source folder contains the required application files.

### Project Structure

```text
productpulse-ai/
│
├── app/
│   └── app.py
│
├── src/
│   └── productpulse/
│       ├── agent.py
│       ├── retrieval.py
│       ├── lakebase.py
│       └── databricks_models.py
│
├── notebooks/
├── data/
├── sql/
├── app.yml
├── databricks.yml
└── requirements.txt
```

**Important:** Select the project root folder, not only the `app` folder, because the application imports Python modules from `src/productpulse`.

### 2. Deploy the Databricks Application

Once the application compute is ready:

1. Open the created Databricks App.
2. Verify its source folder.
3. Verify its resources and environment configuration.
4. Click **Deploy**.
5. Wait for the deployment to complete.
6. Open the application URL.
7. Test the ProductPulse AI interface.

### 3. Deploy Latest Changes

Whenever you make changes to your local project in VS Code, update the deployed application.

Follow this sequence:

**Step 1: Update the project in VS Code**

Make changes to `app.py`, Python modules, YAML or other project files.

**Step 2: Deploy the latest bundle**

Run this command in your project terminal:

```bash
databricks bundle deploy
```

**Step 3: Open Databricks Apps**

Navigate to your ProductPulse AI application.

**Step 4: Click Deploy**

Select the updated project source folder if prompted and deploy the latest version.

**Step 5: Verify the application**

Check deployment status and logs, then open the application to test the latest changes.

The bundle deployment updates workspace files and resources managed by your bundle. The separate Databricks App deployment publishes the application source.

---

## Step 16: Streamlit UI Development (app.py)

The `app.py` file is responsible for creating the user interface through which users interact with the ProductPulse AI Agent.

### What Does app.py Handle?

1. **Application Layout**
   - Creates the main application dashboard.
   - Displays ProductPulse AI branding and navigation.

2. **Prompt Library**
   - Provides predefined questions.
   - Allows users to select example prompts.

3. **User Input**
   - Provides a text input area.
   - Accepts natural-language business questions.

4. **Agent Integration**
   - Connects the UI with `productpulse.agent`.
   - Sends user questions to the agent.

5. **Agent Response**
   - Displays the generated answer.
   - Shows retrieved evidence and relevant information.

6. **Conversation Memory**
   - Maintains session context.
   - Supports follow-up questions.

7. **Status Indicators**
   - Displays application configuration status.
   - Shows SQL, RAG and Lakebase connectivity information where implemented.

### Application Interaction Flow

```text
User Interface (app.py)
          |
          v
User enters a question
          |
          v
productpulse.agent
          |
          v
RAG / SQL / Memory / Hybrid
          |
          v
Display AI-generated answer in Streamlit
```

### Technologies Used

- Python
- Streamlit
- Databricks Apps
- Databricks SQL Warehouse
- Lakebase
- AI Agent Integration

---

## Step 17: Configure Required Permissions

The Databricks App service principal requires appropriate permissions to access Unity Catalog, SQL Warehouse and Lakebase.

We should identify the actual error first rather than assuming every error is permission-related.

### 1. Databricks Permissions (Unity Catalog + SQL Warehouse)

Grant the required permissions to your Databricks App service principal.

| Resource | Permission |
|---|---|
| SQL Warehouse | CAN USE |
| Catalog `adidas_retail_ai` | USE CATALOG |
| Schema `productpulse` | USE SCHEMA |
| `gold_product_daily` | SELECT |
| `gold_issue_daily` | SELECT |
| `silver_document_chunks` | SELECT |

SQL commands:

```sql
GRANT USE CATALOG
ON CATALOG adidas_retail_ai
TO `<APP_SERVICE_PRINCIPAL_ID>`;

GRANT USE SCHEMA
ON SCHEMA adidas_retail_ai.productpulse
TO `<APP_SERVICE_PRINCIPAL_ID>`;

GRANT SELECT
ON TABLE adidas_retail_ai.productpulse.gold_product_daily
TO `<APP_SERVICE_PRINCIPAL_ID>`;

GRANT SELECT
ON TABLE adidas_retail_ai.productpulse.gold_issue_daily
TO `<APP_SERVICE_PRINCIPAL_ID>`;

GRANT SELECT
ON TABLE adidas_retail_ai.productpulse.silver_document_chunks
TO `<APP_SERVICE_PRINCIPAL_ID>`;
```

Also grant **CAN USE** on the SQL Warehouse through its Permissions page.

### 2. Lakebase PostgreSQL Permissions

Open:

**Lakebase → ProductPulse AI → production → SQL Editor**

Select the `databricks_postgres` database.

Grant permissions to the App's actual database runtime identity:

```sql
GRANT USAGE ON SCHEMA public
TO "<APP_DATABASE_RUNTIME_ROLE>";

GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE rag_chunks
TO "<APP_DATABASE_RUNTIME_ROLE>";

GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE conversation_memory
TO "<APP_DATABASE_RUNTIME_ROLE>";

GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO "<APP_DATABASE_RUNTIME_ROLE>";
```

### 3. Important Identity Distinction

The UUID shown in your screenshot is the Databricks App service principal ID.

Do not automatically assume it is also the PostgreSQL runtime username.

For Lakebase, use the actual database role resolved for your App runtime. If it differs, replace the UUID with that role.

### 4. What Each Permission Enables

| Component | Purpose |
|---|---|
| Databricks SQL Warehouse | Executes structured SQL queries. |
| Unity Catalog | Controls access to Gold and Silver tables. |
| Lakebase `rag_chunks` | Stores and retrieves vector embeddings. |
| Lakebase `conversation_memory` | Reads and writes conversation memory. |

---

## Final ProductPulse AI Application

Once deployment is successful, users can:

- Ask product-related questions.
- Retrieve customer reviews and support evidence through RAG.
- Query business metrics through SQL Warehouse.
- Use conversation memory for follow-up questions.
- Receive LLM-generated answers grounded in available business data.

### Final Architecture

```text
Unity Catalog
      |
      v
Delta Lake
      |
      v
Databricks Workflows
      |
      v
Lakebase + pgvector
      |
      v
SQL Warehouse
      |
      v
AI Agent
      |
      v
Databricks Apps (Streamlit)
      |
      v
User Questions and AI-generated Answers
```

**Final workflow:** Configure and deploy the Streamlit application, connect the AI Agent with RAG, SQL and Memory, attach the Lakebase resource, grant the required permissions, and verify the application through the Databricks Apps interface.