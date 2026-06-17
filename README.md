# D2C Customer Churn Intelligence - Part 1: Data Audit & EDA

## Project Overview
This repository contains the standalone, fully reproducible data audit and exploratory data analysis (EDA) pipeline for a Direct-to-Consumer (D2C) personal-care brand. The objective is to surface customer churn patterns, evaluate data quality traps, and isolate behavioral risks prior to modeling.

## Directory Structure
* `eda_audit.ipynb` - Core Jupyter notebook containing the execution code for data cleaning, anti-leakage checks, and plot generation.
* `data_quality_report.md` - Structured audit documenting discovered missing profiles, transactional anomalies, and data treatments.
* `business_memo.md` - Executive facing summary highlighting dataset-backed risk tracks and prioritization rules.
* `requirements.txt` - Python module dependencies required to cleanly run the analysis workspace.

## Setup & Execution Guide
Ensure you have Python 3.10+ installed. Follow these terminal steps to initialize and run this project:

```bash
# 1. Initialize your localized virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

# 2. Install pinned dependencies 
pip install -r requirements.txt