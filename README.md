# YouTube ELT Pipeline (YT_ELT)

An automated **Extract, Load, Transform (ELT)** data pipeline designed to seamlessly fetch YouTube video statistics, store them, and process the data into a PostgreSQL Data Warehouse. 

This project is built to automate the extraction of YouTube metrics, ensure data quality, and create a reliable foundation for data analysis or reporting.

## Tech Stack

- **Orchestration:** Apache Airflow
- **Containerization:** Docker & Docker Compose
- **Database / Data Warehouse:** PostgreSQL
- **Data Quality:** Soda Core (`soda-core-postgres`)
- **Language:** Python 3.10

## ⚙️ How It Works

The pipeline is fully automated via Apache Airflow and runs as a sequence of three main DAGs (Directed Acyclic Graphs):

1. **Extraction (`produce_json`)**
   - Scheduled to run daily.
   - Connects to the YouTube Data API to retrieve the target Playlist ID and its respective Video IDs.
   - Extracts detailed video statistics (views, likes, comments, etc.) and saves the raw data locally in JSON format.

2. **Loading & Transformation (`update_db`)**
   - Triggered automatically after the extraction phase.
   - **Load:** Reads the raw JSON data and inserts it into the **Staging** schema of the PostgreSQL Data Warehouse.
   - **Transform:** Processes, cleans, and moves the data from the Staging layer to the final **Core** schema, making it ready for analytical queries.

3. **Data Quality Validation (`data_quality`)**
   - Triggered immediately after the database update.
   - Uses **Soda** to run automated data quality tests.
   - Validates both the `staging` and `core` schemas to ensure data integrity, prevent duplicates, and guarantee reliability across the pipeline.
