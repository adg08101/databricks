# Databricks Workspace Assets

This repository contains Databricks-oriented notebooks, exports, and sample datasets.

## New to Databricks?

If you do not have an account yet, create one on the official Databricks site and start with the free/trial option. It is a great way to explore notebooks, Spark, and Delta Lake at no cost at first (until usage limits are reached).

Small encouragement: if you want to get the most from this repo, set up your Databricks account first and run the notebooks there.

## Reorganized structure

```text
.
├── data/
│   └── samples/
│       ├── heart.csv
│       └── loans_parquet.csv
├── notebooks/
│   ├── dbc/
│   │   └── prediction-streaming .dbc
│   └── ipynb/
│       └── Databricks Delta Lake.ipynb
└── sql/
    └── Caso Práctico_ Análitica de datos Poblacionales.sql
```

## What is related to what

- `notebooks/ipynb/Databricks Delta Lake.ipynb`
  - Delta Lake demo notebook in Spanish.
  - Uses Spark + Databricks utilities (`dbutils`) and DBFS paths.
  - Conceptually related to loans dataset examples and streaming/batch behavior.

- `notebooks/dbc/prediction-streaming .dbc`
  - Newly added Databricks archive export (`.dbc`).
  - Internally contains a Python Databricks notebook named **"Predicción en Streaming con Spark ML y Spark Streaming"**.
  - Related to Spark Streaming + ML workflow demonstrations.

- `sql/Caso Práctico_ Análitica de datos Poblacionales.sql`
  - Databricks SQL notebook export in JSON format (NotebookV1), not plain SQL-only script.
  - Includes `%python` and SQL cells focused on population and sales-price analytics.

- `data/samples/heart.csv`
  - Standalone sample tabular dataset.

- `data/samples/loans_parquet.csv`
  - Local sample CSV likely intended to complement Delta/loans examples.

## Important notes

- Several files are Databricks notebook exports serialized as JSON (`NotebookV1`) even if extensions are `.sql` or `.dbc`.
- `prediction-streaming .dbc` has a space before `.dbc`; keep this in mind for scripts/automation paths.
- Notebook content references cloud/runtime-specific resources:
  - `/databricks-datasets/...`
  - `/dbfs/tmp/...`
  - `dbutils`
  These require Databricks runtime and may not run directly in a local Python/Jupyter environment.
- Most notebook text and labels are in Spanish.

## Suggested next cleanup (optional)

- Rename `prediction-streaming .dbc` to remove the space before extension.
- Standardize naming (`Analítica` vs `Análitica`) if you want consistent accents/spelling across files.
- Add a `requirements` or environment note if you plan to run parts outside Databricks.
