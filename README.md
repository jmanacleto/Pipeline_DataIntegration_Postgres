> *English README for recruiters & ATS — Pipeline ETL em Python para integração de arquivos CSV e DBF no PostgreSQL.*

# CSV & DBF Data Integration Pipeline to PostgreSQL

An ETL script (`CON_versor_catenador.ipynb`) that reads legacy `.dbf` (via `dbfread`) and `.csv` files, standardizes schemas, cleans missing values and text encoding (`unidecode`), and loads the consolidated dataset into **PostgreSQL** via **SQLAlchemy** and `psycopg2`.

---

## Problem

Public-sector and legacy health/administrative datasets frequently arrive split across `.dbf` and `.csv` files with inconsistent column names, encoding issues, and mixed types before they can be queried in a relational database.

## Solution & Architecture

1. **Extract:** Iterates over directories containing `.dbf` (`dbf_to_dataframe`) and `.csv` files and concatenates them into unified Pandas DataFrames.
2. **Transform:** Normalizes column formatting, handles missing values, and casts data types (`tratamento`).
3. **Load:** Connects to PostgreSQL via SQLAlchemy (`psycopg2`) and writes the consolidated table (`to_sql`).

## Stack

- **Python** · **Pandas** · **NumPy**
- **dbfread** · **Unidecode**
- **SQLAlchemy** · **psycopg2** · **PostgreSQL**

## How to Run

1. Install dependencies:
   ```bash
   pip install pandas numpy unidecode dbfread psycopg2-binary sqlalchemy jupyter
   ```
2. Configure your PostgreSQL connection credentials via environment variables (do not hardcode passwords).
3. Open and run `CON_versor_catenador.ipynb` in Jupyter or VS Code pointing to your input directory.

## Honest Limitations

- Designed as a single-notebook batch ETL script without automated tests, incremental watermarking, or orchestrator scheduling (e.g., Airflow).
- Requires local `.dbf`/`.csv` input files and a running PostgreSQL instance to execute.
