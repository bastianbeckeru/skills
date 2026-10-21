---
name: athena-feature-sql
description: Writes Trino / AWS Athena SQL that builds feature tables as modular CTE blocks joined on entity and snapshot. Use when writing or refactoring Athena or Trino queries, or computing features in SQL.
---

# Athena feature SQL

A query is a set of **building blocks**: one CTE per data source or feature group, each extracting and aggregating independently, assembled in a final `SELECT`.

## Query structure

1. **Blocks.** One CTE per distinct source or feature group (e.g. `demographic_features`, `transaction_features`, `activity_features`), each with a single responsibility and keyed by the entity and snapshot (e.g. `user_id`, `snapshot_month`).
2. **Filter early.** Apply partition and date filters inside the block that reads the table, so Athena scans as few partitions as possible.
3. **Assembly.** The final `SELECT` starts from the entity/snapshot spine and `LEFT JOIN`s every block on the entity key and snapshot, so an entity missing from one block keeps its row.

## Standards

- **Engine**: Trino SQL as run by AWS Athena (Trino functions and syntax).
- **Comment-free**: queries carry no `--` or `/* */` comments; CTE and column names carry the meaning.
- **Formatting**: uppercase SQL keywords, consistent indentation.
- **Columns**: list each column explicitly in every `SELECT`.
- **Joins**: join on the entity/snapshot keys; every join has an explicit `ON` condition.

## Feature naming

- English, snake_case, descriptive: `user_id`, `total_monthly_spend`, `avg_transaction_amount_last_30d`.
- Put the aggregation window in the name whenever one applies: `_30d`, `_monthly`, `_12m`.

## Done when

Every source or feature group lives in its own CTE, the final `SELECT` left-joins all of them on entity and snapshot, and every feature column follows the naming rules.
