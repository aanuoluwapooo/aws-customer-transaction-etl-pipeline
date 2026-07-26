# AWS Customer Transaction ETL Pipeline

## Project Overview

This project demonstrates the design and implementation of an end-to-end ETL pipeline using Python and AWS data engineering concepts.

The pipeline extracts customer transaction data, validates records against business rules, separates valid and invalid records, stores clean data in Parquet format, and prepares the dataset for analytics.

---

## Business Problem

Financial organisations process thousands of customer transactions daily. Poor-quality data, including duplicate transactions, missing values and invalid records, can lead to inaccurate reporting and poor business decisions.

This project demonstrates how automated ETL processes improve data quality before data reaches reporting systems.

---

## Project Objectives

- Extract transaction data from the Raw layer
- Validate customer transaction data
- Remove invalid records
- Separate processed and quarantined data
- Store processed data in Parquet format
- Simulate an AWS Data Lake architecture
- Prepare data for analytics using Amazon Athena

---

## Technologies Used

- Python
- Pandas
- Amazon S3
- AWS Glue
- AWS Glue Crawler
- AWS Glue Data Catalog
- Amazon Athena
- Amazon CloudWatch
- SQL
- Parquet
- Git
- GitHub

---

## ETL Workflow

### Extract
- Read customer transaction data from the Raw layer.

### Transform
Applied automated data quality validation to identify:
- Missing Customer IDs
- Missing Transaction IDs
- Negative transaction amounts
- Duplicate transactions
- Incomplete transactions

### Load
- Save valid records to the Processed layer in Parquet format.
- Save invalid records to the Quarantine layer for further investigation.

---

## Project Structure

```text
aws-customer-transaction-etl-pipeline
│
├── python
├── sql
├── s3
│   ├── raw
│   ├── processed
│   └── quarantine
├── architecture
├── screenshots
├── README.md
├── requirements.txt
└── .gitignore
```

---

## SQL Analytics

The repository contains sample Amazon Athena SQL queries used to analyse processed customer transaction data.

---

## Project Results

- Extracted 20 customer transaction records.
- Validated all records using business rules.
- Processed 15 valid records.
- Identified 5 invalid records.
- Stored clean data in Parquet format.
- Stored invalid records in a Quarantine layer.
- Prepared data for analytics using Amazon Athena.

---

## Future Improvements

- Automate the pipeline using AWS Glue Jobs.
- Schedule ETL execution using Amazon EventBridge.
- Store processed datasets in Amazon Redshift.
- Build dashboards using Amazon QuickSight.
- Configure CloudWatch alerts for ETL monitoring.
