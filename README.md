# Tokyo Olympics 2021: Azure Data Engineering Pipeline

An end-to-end batch data pipeline on **Microsoft Azure**. It ingests the Tokyo 2021 Olympics dataset, lands it in a data lake, transforms it with **PySpark on Azure Databricks**, and serves it for SQL analytics in **Azure Synapse Analytics**.

![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Synapse](https://img.shields.io/badge/Synapse%20Analytics-0078D4?logo=microsoftazure&logoColor=white)

---

## Architecture

```mermaid
flowchart LR
    SRC["Source<br/>Tokyo 2021 CSV files<br/>(GitHub, HTTP)"]
    ADF["Azure Data Factory<br/>Copy pipeline"]
    subgraph ADLS["ADLS Gen2: container tokyo-olympic-data"]
        RAW["raw-data/"]
        TRN["transformed-data/"]
    end
    DBX["Azure Databricks<br/>PySpark notebook"]
    KV["Databricks secret scope<br/>(Azure Key Vault)"]
    SYN["Azure Synapse Analytics<br/>Lake Database + SQL in Synapse Studio"]

    SRC -->|HTTP linked service| ADF --> RAW
    RAW -->|mounted via service principal| DBX
    KV -.->|client id, secret, tenant| DBX
    DBX -->|clean CSVs| TRN --> SYN
```

| Step | Service | What happens |
|---|---|---|
| 1. Ingest | **Azure Data Factory** | Copy activities pull the 5 CSV files over HTTP into `raw-data/` in ADLS Gen2 |
| 2. Store | **ADLS Gen2** | Hierarchical-namespace storage, split into `raw-data/` and `transformed-data/` zones |
| 3. Transform | **Azure Databricks** | PySpark notebook mounts the lake with an **Azure AD service principal (OAuth)**, then cleans, analyses and writes the data |
| 4. Analyse | **Azure Synapse Analytics** | Lake Database with tables on `transformed-data/`, queried with SQL in Synapse Studio |

---

## Dataset

[`data/raw/`](data/raw) holds the 5 source files:

| File | Rows | Columns |
|---|---:|---|
| `Athletes.csv` | 11,085 | PersonName, Country, Discipline |
| `Coaches.csv` | 394 | Name, Country, Discipline, Event |
| `EntriesGender.csv` | 46 | Discipline, Female, Male, Total |
| `Medals.csv` | 93 | Rank, TeamCountry, Gold, Silver, Bronze, Total, Rank by Total |
| `Teams.csv` | 743 | TeamName, Discipline, Country, Event |

---

## Transformation Notebook

[`notebooks/tokyo_olympic_transformation.ipynb`](notebooks/tokyo_olympic_transformation.ipynb) (exported from Databricks, with run outputs):

1. **Secure mount:** ADLS Gen2 is mounted with OAuth client credentials read from a **secret scope**, so nothing is hard-coded. The mount is skipped if it already exists, so the notebook can be re-run safely.
2. **Read:** a single `read_csv()` helper reads all files, with the correct **character encoding** per file. Athletes, Coaches and Teams are Windows-1252, and reading them as UTF-8 turns names like *Côte d'Ivoire* into `C�te d'Ivoire`.
3. **Data types:** `inferSchema` loads gender entry counts as strings, so they are cast to `IntegerType`.
4. **Standardised columns:** `Rank by Total` becomes `Rank_By_Total` and `TeamCountry` becomes `Team_Country`. Names without spaces work cleanly with Synapse and Parquet.
5. **Analysis:**
   - Countries ranked by gold medals
   - Female/male **share of entries** per discipline
6. **Write:** each table is written to `transformed-data/<table>/` as a single CSV with a header (`repartition(1)`; the files are small).

### Insights from the data
- **USA** topped the gold count with **39** gold (113 total), ahead of **China** (38 gold) and host nation **Japan** (27 gold).
- **93** countries won at least one medal, and athletes came from **206** countries.
- Across **46** disciplines, entries were **48% female** (5,432) and 52% male (5,884). Tokyo 2021 was the closest Games to gender parity at the time.

---

## Analysis in Azure Synapse

In Azure Synapse Analytics, I created a Lake Database with tables on the transformed data in ADLS Gen2 and ran SQL queries in Synapse Studio for analysis.

---

## Repository Structure

```
.
├── data/raw/                                   # Source CSVs (as ingested by ADF)
├── notebooks/tokyo_olympic_transformation.ipynb  # Databricks PySpark transformation
└── README.md
```

---

## How to Reproduce

1. **Storage:** create an ADLS Gen2 account with container `tokyo-olympic-data` and folders `raw-data/` and `transformed-data/`.
2. **Ingest:** in Azure Data Factory, create an HTTP linked service and a copy pipeline for each CSV into `raw-data/`, then run it.
3. **Access:** register an app (service principal) in Microsoft Entra ID and give it the **Storage Blob Data Contributor** role on the storage account.
4. **Secrets:** store the client ID, client secret and tenant ID in Azure Key Vault and create a Databricks secret scope named `tokyo-olympic-scope`, using the keys `sp-client-id`, `sp-client-secret` and `tenant-id`.
5. **Transform:** import the notebook into Databricks and run all cells.
6. **Analyse:** in Synapse Studio, create a Lake Database with tables on `transformed-data/` and query them with SQL.

---

## Possible Enhancements

- Write **Delta/Parquet** instead of CSV, and use **Unity Catalog external locations** instead of mounts (mounts are legacy in Databricks)
- Trigger the Databricks notebook from the **ADF pipeline**, so ingestion and transformation run as one orchestrated job
- Add data-quality checks, such as `Gold + Silver + Bronze = Total` and `Female + Male = Total`
- Add a **Power BI** report on top of Synapse

---

## Acknowledgements

Built while following [Darshil Parmar's Tokyo Olympic Azure Data Engineering project](https://github.com/darshilparmar/tokyo-olympic-azure-data-engineering-project). I deployed it on my own Azure subscription, then improved the notebook: secret-scope authentication, an idempotent mount, encoding fixes, standardised column names and bug fixes.
