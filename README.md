# NYC Jobs Data Engineering Assessment

## Overview
This project demonstrates a complete PySpark-based data engineering workflow using the NYC Jobs dataset.  
The notebook includes data ingestion, cleaning, transformation, feature engineering, KPI generation, visualization, and validation through unit tests.

The goal is to build a reproducible, scalable, and reviewer‑friendly pipeline that reflects real-world data engineering practices.

---

## Project Structure



---

## Key Features

### 1. Data Cleaning & Preparation
- Removed invalid characters and sanitized column names.
- Handled missing values and inconsistent data types.
- Standardized date formats and casted fields appropriately.

### 2. Feature Engineering
- Annualized salary calculation for hourly and daily postings.
- Degree classification using keyword matching.
- Full‑time indicator derived from job type.
- Posting year extraction for trend analysis.

### 3. Redundant Column Removal
- Dropped non-essential or duplicate fields based on profiling.
- Ensured KPI logic remained unaffected.

### 4. KPI Generation
- Average annualized salary by job category.
- Count of full‑time vs part‑time roles.
- Distribution of job postings by year.
- Degree requirement breakdown.

### 5. Visualization
- Added charts (e.g., salary distribution) using Matplotlib/Seaborn.
- Supports analytical interpretation of KPIs.

### 6. Validation & Testing
- Included multiple assertion-based test cases.
- Ensured correctness of transformations and KPIs.
- Verified schema consistency and value ranges.

---

## Tools & Technologies
- **PySpark** (core processing engine)
- **Google Colab** (execution environment)
- **Parquet** (efficient storage format)
- **Matplotlib / Seaborn** (visualization)
- **Python 3.x**

---

## How to Run the Notebook
1. Open the notebook in Google Colab or any PySpark-enabled environment.
2. Install dependencies if needed:
   ```bash
   pip install pyspark
