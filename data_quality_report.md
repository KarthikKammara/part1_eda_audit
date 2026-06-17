# Data Quality & Integrity Audit Report

## 1. Executive Summary
This audit outlines the structural anomalies, missing values, and leakage risks identified within the D2C Personal Care brand dataset package as of the snapshot date (`2025-09-30`). All findings are addressed with explicit treatment recommendations to protect downstream machine learning features.

## 2. Dataset Ingestion Profiles & Quality Anomalies

### A. Customer Core Profile (`customers.csv`)
* Missing Values:  `loyalty_tier` and `skin_type` contain structural missing fields (`None` or `NA` strings).
* Treatment Recommendation:  Convert missing values to an explicit category string `'Unknown'` to preserve the rows for cohort segmentation.

### B. Transactional Ledger (`orders.csv`)
* Duplicate-Like Records:  Multiple row entries contain `order_id` fields appended with a `_DUP` suffix, creating artificial inflation of order volume.
* Missing Values:  The `rating` column contains ~80 missing entries where transactions occurred without post-purchase user feedback.
* Outlier Values:  The `gross_amount` column contains extreme transactional right-skew outliers reaching up to ₹24,789.
* Treatment Recommendation:  Drop rows where `order_id` matches the `_DUP` regex filter. For missing ratings, isolate from rolling averages or assign a dedicated neutral indicator value. Apply a 99th percentile clip to `gross_amount` to prevent variance distortion during modeling.

### C. Post-Snapshot Risk Exposure
* Data Leakage Vector:  `orders.csv` contains rows with `order_date > 2025-09-30`. 
* Treatment Recommendation:  Hard-stop filtration sequence. Drop all transaction records beyond the snapshot timeline for feature-engineering tasks.

## 3. Key Relationships & Database Merging Guide
All downstream analysis will join datasets via a left join from `customers.csv` on the primary key `customer_id`. Referential integrity was verified at 100% across all matching relational tables.
