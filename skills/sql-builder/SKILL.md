---
name: sql-builder
description: Builds SQL queries for Trino/AWS Athena with a modular, block-style structure, ensuring readability, maintainability, and performance optimization.
---

## Feature Naming
- Language: All feature names must be written in English.
- Naming Convention: Use snake_case with clear, descriptive names (e.g., user_id, total_monthly_spend, avg_transaction_amount_last_30d).
- Grain & Timeframes: Explicitly indicate time aggregation windows in the column name where relevant (e.g., _30d, _monthly, _12m).

## SQL Query Standards (Trino / AWS Athena)
- Execution Engine: Write queries compatible with the Trino engine (AWS Athena).
- No Comments: Queries must contain zero comments (-- or /* ... */). Logic should be self-explanatory through clean naming and CTE structuring.
- Readability & Formatting: Use Common Table Expressions (CTEs) to break complex logic into logical, sequential steps. Keep formatting consistent with standard SQL capitalization keywords.
- Performance Optimization:
  - Avoid SELECT *; explicitly select only required columns.
  - Filter early in CTEs to minimize scanned data partitions.
  - Use efficient join keys and avoid unnecessary Cartesian products.

## Modular Query Architecture (Building Block Pattern)
Queries must follow a modular, block-style structure using Common Table Expressions (CTEs) to ensure readability and maintainability:

- Single Responsibility Blocks: Define separate CTEs for distinct data sources or functional feature groups (e.g., demographic features, transaction features, activity features).
- Domain Extraction: Extract and aggregate logic independently within its dedicated CTE block.
- Unified Assembly: Combine all individual blocks into a single primary table in the final SELECT statement by joining them on the entity key and temporal snapshot (e.g., user_id and snapshot_month). Use LEFT JOIN to prevent data loss when an entity lacks records in a specific module.