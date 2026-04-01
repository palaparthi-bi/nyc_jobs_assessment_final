# MyDocument.md

## Learnings
- Strengthened practical skills in PySpark for data cleaning, transformation, and feature engineering.
- Improved understanding of schema handling, type casting, and dealing with messy CSV data in distributed environments.
- Learned how to design a reproducible data engineering workflow using Spark, Colab, and Parquet outputs.
- Gained confidence in writing and validating unit tests to ensure correctness of transformations.
- Enhanced ability to structure notebooks for clarity, reviewer‑friendliness, and portability.

## Challenges
- Encountered CSV misalignment and mixed data types, requiring careful parsing and column sanitization.
- Faced issues with date casting (`DateType` vs `TimestampType`) and resolved them with flexible validation logic.
- Managed Colab runtime resets, which required re‑initializing Spark and re‑loading datasets multiple times.
- Ensured that dropping redundant columns did not break KPI calculations or downstream logic.
- Dealt with Spark’s strict schema enforcement and adjusted transformations accordingly.

## Considerations
- Prioritized clean, readable, and reproducible code to ensure a smooth reviewer experience.
- Saved processed data in Parquet format for efficient storage and downstream use.
- Added visualizations to present KPI insights clearly and support analytical interpretation.
- Ensured that all business rules (salary annualization, degree classification, full‑time indicator) were consistently applied.
- Used assertions and test cases to validate the pipeline end‑to‑end.

## Assumptions
- Annualized salary was calculated using:
  - 2080 hours per year for hourly postings
  - 260 working days per year for daily postings
- Degree classification was based on keyword matching in the job requirements text.
- Full‑time indicator was derived from job type and assumed to be binary (0 or 1).
- Removed descriptive or redundant columns (e.g., `Posting Updated`, `Process Date`, `Post Until`) as they were not required for KPIs.
- The dataset was assumed to be representative and free of intentional anomalies.

## Conclusion
This project demonstrates a complete PySpark‑based data engineering workflow, including:
- Data ingestion, cleaning, and transformation
- Feature engineering and column optimization
- KPI generation and visualization
- Validation through unit tests and assertions
- A clear proposal for deployment and triggering in production

All requirements of the assessment have been met, and the solution is ready for submission and review.
