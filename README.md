# Data Pipeline Optimization Framework

Data Engineering + Data Reliability project for improving slow, expensive, and hard-to-monitor data pipelines.

## Overview

Many companies have data pipelines that technically work, but they are slow, expensive, difficult to monitor, and hard to trust. A common issue is that pipelines are built quickly for reporting needs, but over time they become inefficient because of full reloads, large CSV scans, missing data quality checks, no reconciliation, and no visibility into runtime or failure impact.

This project is a data engineering process improvement case study. It starts with an inefficient retail analytics pipeline and improves it using incremental loading, Parquet conversion, partitioning, data quality checks, reconciliation, and pipeline monitoring.

The goal is to move a pipeline from:

```text
Slow + unreliable + hard to monitor
```

to:

```text
Optimized + trusted + measurable + operationally visible
```

## Problem Statement

Organizations often face pipeline issues such as:

- Full historical reloads on every run
- Large CSV scans
- Slow reporting refresh
- No incremental load strategy
- No partitioning
- No data quality validation
- No source-to-target reconciliation
- No pipeline runtime tracking
- No clear visibility into failures
- No before-and-after performance measurement

These problems increase cost, delay reporting, and reduce trust in business dashboards.

This project solves the problem by creating a framework that compares a baseline slow pipeline with an optimized pipeline and clearly measures the improvement.

## Thought Process

The project is built around process improvement, not only pipeline development.

The approach:

1. Simulate a slow retail analytics pipeline.
2. Measure baseline runtime, records processed, and data scanned.
3. Identify bottlenecks such as full reloads, CSV scans, and missing validation.
4. Redesign the pipeline using bronze, silver, and gold layers.
5. Convert CSV data into Parquet format.
6. Add incremental loading to process only new or changed records.
7. Add partitioning to reduce unnecessary data scanning.
8. Add data quality checks and reconciliation.
9. Track runtime, status, failures, and freshness.
10. Build a before-and-after dashboard to prove improvement.

## Proposed Solution

The framework contains two versions of the pipeline.

### Baseline Pipeline

The baseline pipeline represents a common inefficient process:

- Full data reload
- CSV-based processing
- No partitioning
- No quality checks
- No monitoring
- No reconciliation

### Optimized Pipeline

The optimized pipeline improves the process using:

- Incremental loading
- Parquet file format
- Partitioning by date
- Bronze, silver, and gold layers
- Data quality checks
- Source-to-target reconciliation
- Pipeline monitoring
- Performance comparison dashboard

## Novelty

This project is not just another ETL pipeline. The novelty is the optimization journey:

```text
Baseline pipeline -> bottleneck analysis -> optimized pipeline -> measurable improvement
```

Instead of only showing the final result, the project shows how the pipeline was improved step by step.

Unique elements:

- Before-and-after performance comparison
- Pipeline runtime tracking
- Incremental load design
- Data scanned reduction
- Data quality and reconciliation layer
- Pipeline health monitoring
- Operational visibility dashboard
- Business impact view of technical improvements

## Architecture

```text
Retail Source Data
Orders, Customers, Products, Inventory, Payments
        |
        v
Baseline Pipeline
Full reload + CSV scan + no monitoring
        |
        v
Bottleneck Analysis
Runtime, records processed, file size, data scanned
        |
        v
Optimized Pipeline
Incremental load + Parquet + partitioning
        |
        v
Bronze Layer
Raw data
        |
        v
Silver Layer
Cleaned and standardized data
        |
        v
Gold Layer
Business KPI tables
        |
        v
Quality + Reconciliation + Monitoring
        |
        v
Performance Dashboard
```

## Tech Stack

- Python
- Pandas
- SQL
- Parquet
- PyArrow
- DuckDB / PostgreSQL
- Streamlit
- Pytest
- GitHub
- PySpark-ready structure
- Databricks-ready structure

## Key Features

### Baseline Pipeline

Simulates an inefficient retail analytics pipeline with full reloads, CSV processing, no partitioning, no incremental logic, and no monitoring.

### Optimized Pipeline

Improves the pipeline using incremental loading, Parquet conversion, partitioning, data quality validation, reconciliation, and monitoring.

### Data Quality Checks

Checks include:

- Null checks
- Duplicate checks
- Negative value checks
- Invalid date checks
- Referential integrity checks

### Source-to-Target Reconciliation

Reconciliation includes:

- Row count comparison
- Unique key comparison
- Sales amount comparison
- Payment amount comparison
- Inventory quantity comparison

### Pipeline Monitoring

Tracks:

- Pipeline name
- Start time
- End time
- Runtime
- Status
- Records processed
- Failed records
- Data freshness

### Performance Comparison

Compares:

- Runtime before and after optimization
- Records processed
- File size
- Data scanned
- Full reload vs incremental load
- CSV vs Parquet

## Expected Improvement

Before optimization:

- Full reload
- Large CSV scans
- No monitoring
- No data quality checks

After optimization:

- Incremental load
- Parquet format
- Partitioned data
- Automated data quality checks
- Reconciliation
- Pipeline monitoring

## Repository Structure

```text
data-pipeline-optimization-framework/
├── data/
│   ├── raw/
│   ├── bronze/
│   ├── silver/
│   ├── gold/
│   └── optimized/
├── src/
│   ├── data_generation/
│   ├── baseline/
│   ├── optimized/
│   ├── ingestion/
│   ├── transformation/
│   ├── quality/
│   ├── reconciliation/
│   ├── monitoring/
│   └── reporting/
├── dashboard/
│   └── streamlit_app.py
├── reports/
├── tests/
├── docs/
│   ├── business_problem.md
│   ├── optimization_strategy.md
│   ├── architecture.md
│   └── before_after_results.md
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

## Expected Outputs

- `reports/dq_report.csv`
- `reports/reconciliation_report.csv`
- `reports/pipeline_run_log.csv`
- `reports/performance_comparison.csv`
- `data/gold/gold_daily_sales_kpi.parquet`
- `data/gold/gold_inventory_kpi.parquet`
- `data/gold/gold_customer_kpi.parquet`

## How to Run

```bash
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
python src/data_generation/generate_sample_data.py
python src/baseline/run_baseline_pipeline.py
python src/optimized/run_optimized_pipeline.py
python src/quality/dq_checks.py
python src/reconciliation/reconciliation.py
streamlit run dashboard/streamlit_app.py
pytest
```

## Dashboard Plan

- Pipeline Health
- Baseline vs Optimized Runtime
- Data Quality Report
- Reconciliation Report
- Daily Sales KPI
- Inventory KPI
- Performance Improvement Summary

## Future Enhancements

- Add PySpark implementation.
- Add Databricks and Delta Lake version.
- Add Airflow or Dagster orchestration.
- Add Docker support.
- Add GitHub Actions CI pipeline.
- Add AWS S3 or Azure ADLS storage layer.
- Add cost optimization metrics.
- Add alerting for failed pipelines.
- Add automated root cause classification.

## Project Positioning

This project demonstrates practical Data Engineering skills beyond basic ETL. It focuses on diagnosing pipeline bottlenecks, redesigning the pipeline, implementing measurable improvements, and making the final system trusted and operationally visible.
