### Azure Data Factory (ADF)
1. Azure Data Factory (ADF) is a cloud-based ETL/ELT tool.
2. It allows you to extract, transform, and load (ETL) or extract, load, and transform (ELT) data from various sources to destinations.
   
Source ---------------- ETL/ELT ---------------- Destination

SQL DB Connectors Data Lake

CSV Files

APIs

HTTP Connections

4. Connectors are used to connect to different data sources.
5. Transformations can be done using Data Flows, which run on Spark behind the scenes.
6. ADF provides a GUI-based interface, so transformations can be done without writing code.

### 1. Key Azure Concepts
#### Resource Group
- Acts as a **folder** to hold all Azure resources.
- Example: If you create a Data Factory or Storage Account, both will be saved under a **Resource Group**.
### Resource
- Individual services within Azure.
- Examples:
  - **Azure Data Factory** (for ETL/ELT)
  - **Azure Data Lake / Blob Storage** (for storage)

### 2. Creating Azure Resources
#### Step 1: Create Resource Group
1. In Azure Portal → Click **Resource groups** → **+ Create**.
2. Enter a **name** → **Review + Create** → Resource group created.

#### Step 2: Create Storage Account (Data Lake)
1. Click **Create resource** → Search for **Storage account (Microsoft)**.
2. Enter a **unique name**.
3. **Primary service:**  
   Choose **Azure Blob Storage** or **Azure Data Lake Gen2**.
4. **Performance:** Standard  
   **Redundancy:** LRS (Locally Redundant Storage – cheapest).
5. To create a **Data Lake**, enable **Hierarchical Namespace**.
6. Click **Next → Next → Create**.

✅ **Data Lake is ready.**

#### Step 3: Create Azure Data Factory
1. Go to **Create resource** → Search for **Data Factory**.
2. Enter a **unique name** → **Next → Create**.
3. Once created, click **Go to resource**.

### 4. Linked Services and Datasets
#### Linked Service
Defines the **connection** between ADF and a data source or destination.

SQL DB -------------> ADF --------------> Data Lake

(Linked Service connection)

#### Dataset
Represents **specific data** (like a table or file) within the linked service.
Example:  
If SQL DB has tables `t1`, `t2`, `t3` — choosing `t3` creates a **dataset** for that table.

### 5. Working with Storage Account
1. Go to your **Storage Account** → **Containers** (this is your Data Lake).
2. Create containers:
   - **Source** container → upload source CSV files.
   - **Destination** container → for copied/transformed files.

### 6. Azure Data Factory Studio (ADF UI)

ADF has 4 main tabs:

| Tab | Purpose |
|-----|----------|
| **Author** | Create and edit pipelines, datasets, and activities. *(90% of work happens here)* |
| **Monitor** | Monitor pipeline runs and activities. |
| **Manage** | Manage linked services, integration runtimes, triggers, etc. |
| **Home** | Dashboard and quick-start actions. |

### 7. Creating Linked Services
1. Go to **Manage tab** → **Linked Services** → **+ New**.
2. Choose the required connector (e.g., Azure Data Lake Gen2).
3. Enter:
   - **Name:** linked_datalake  
   - **Authentication:** Use default method.
4. Click **Create**.

✅ **Linked Service created.**

### 8. Copy Activity (Data Migration)
Used to **copy/migrate data** from **source to destination**.

Source ---------------- Copy Data Activity ---------------- Sink (Destination)

#### Steps:
1. Go to **Author tab** → **Pipelines** → **+ New pipeline**.
2. Name it (e.g., `Copy_CSV_Pipeline`).
3. From **Activities**, drag **Copy Data**.

**In Copy Data Activity:**

#### Source
- Click **+ New dataset** → Select **Azure Data Lake Gen2 → Delimited Text (CSV)**.
- Name it `csv_source`.
- Select the **linked service**.
- Choose **file path** → browse to **source** container and select file.
- **Import schema:** None → OK.
- Preview data if needed.

#### Sink (Destination)
- Click **+ New dataset** → Azure Data Lake Gen2 → Delimited Text.
- Name it `sink_csv`.
- Select **linked service**.
- Choose **destination folder path**.
- **Import schema:** None → OK.

#### Run the Pipeline
- Click **Debug** → executes pipeline.
- Check destination container → new folder/file created.

✅ **Data successfully copied from Source to Destination.**

### 9. Copy Data from API to Data Lake

Goal: Copy data from an **API or GitHub** to **Data Lake**.

#### Steps:
1. Create **New Pipeline** → name it `pipeline_git`.
2. Add **Copy Data** activity → name it `copyGit`.

**Source:**
- Choose **HTTP** connector.
- Format: **Delimited Text**.
- Name: `source_git`.
- Create a **new linked service**:
  - **Name:** `linked_git`
  - **Base URL:** (from GitHub → Raw file URL → copy part up to `.com`)
  - **Authentication:** Anonymous
  - Click **Create**.
- **Relative URL:** (rest of the URL after `.com`)
- **Import schema:** None.
- Preview data → confirm data loads.

**Sink:**
- Choose **Azure Data Lake Gen2 → CSV**.
- Name: `sink_git`.
- Linked service: select existing Data Lake.
- File path: select destination folder.
- **Import schema:** None → OK.

✅ **Run pipeline** → API/CSV data from GitHub copied into Data Lake.

## 10. Key Terms Recap

| Term | Definition |
|------|-------------|
| **ADF** | Azure Data Factory — ETL/ELT tool. |
| **ETL** | Extract → Transform → Load. |
| **ELT** | Extract → Load → Transform. |
| **Linked Service** | Connection to a data source/destination. |
| **Dataset** | Represents actual data (table, file). |
| **Pipeline** | Workflow that defines the data movement or transformation. |
| **Copy Activity** | Copies data from source to sink. |
| **Sink** | Destination data store. |


## 11. Visual Flow (Diagram)
![ADF workflow.png](ADF%20workflow.png)









