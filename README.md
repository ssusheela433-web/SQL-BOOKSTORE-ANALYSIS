# Online Bookstore SQL Analysis

A SQL case study analyzing sales, inventory, and customer behavior for a fictional online bookstore.

**Tools:** PostgreSQL · SQL · Data Analysis

## Overview

This project analyzes transactional data from a fictional online bookstore to answer real operational and business questions using SQL. The dataset covers three connected areas: the book catalog and inventory, the customer base, and the orders placed. The goal was to go beyond simple querying and answer questions a bookstore manager, marketing team, or inventory planner would actually ask — each query is paired with its result and a short business insight explaining what the number means and what action it points to.

**Dataset:** 3 tables (Books, Customers, Orders), 500 rows each, related through foreign keys — each order links a customer to a book.

## Key Insights

- **Catalog vs. demand mismatch:** Fiction has the most titles in the catalog (60) but the *lowest* units sold (225) of any genre — inventory is misallocated relative to actual demand. Mystery, Science Fiction, and Fantasy all outsell it despite smaller catalog shares.
- **Oversold inventory:** At least 5 titles show negative remaining stock (up to -18 units), meaning orders were fulfilled beyond recorded inventory — a stock-sync or procurement lag that should be fixed before it affects customer experience.
- **Bulk-order behavior:** 87.6% of orders involve more than one copy and 94.6% exceed $20 — this customer base behaves more like small-scale resellers or gift-bulk buyers than typical single-book retail shoppers.
- **Long-tail demand:** No single book or author dominates sales (top book: 4 orders; top author: 28 units out of 500 orders total). Success here depends on breadth of catalog and consistent stock across titles, not a handful of bestsellers.
- **Retention opportunity:** 139 customers (~28% of the customer base) have already ordered more than once — a ready-made segment for a loyalty or repeat-purchase campaign, led by top spender Kim Turner ($1,398.90 lifetime spend).

## Approach

The project is structured in two parts:
1. **Foundational queries** — filtering, sorting, single-table aggregation (11 queries)
2. **Advanced queries** — multi-table joins, GROUP BY/HAVING, and business-logic questions spanning sales, inventory, and customer behavior (9 queries)

## Skills Demonstrated

| Skill | Where Used |
|---|---|
| Filtering (WHERE) | Foundational Q1–Q4, Q7–Q8 |
| Aggregation (SUM, AVG, COUNT) | Foundational Q5, Q11; Advanced Q1–Q2, Q6, Q8 |
| Sorting & LIMIT | Foundational Q6, Q10; Advanced Q4–Q5 |
| JOINs across tables | Advanced Q1, Q3–Q9 |
| GROUP BY / HAVING | Advanced Q1, Q3, Q4, Q6, Q8 |
| LEFT JOIN + COALESCE (null handling) | Advanced Q9 |
| Business interpretation of results | Every query — insight written for each |

## Full Report

The complete write-up — all 20 queries, results, and per-query business insights — is included in this repo:

📄 [Online_Bookstore_SQL_Project.pdf](./Online_Bookstore_SQL_Project.pdf)

---
Prepared by Abhilash Govind Shetty
