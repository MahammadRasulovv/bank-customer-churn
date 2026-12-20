# Bank Customer Churn Analysis

Oracle SQL project for modeling customer and churn data, synchronizing updated records, and exploring customer churn with aggregate and analytic queries.

## Project contents

| File | Description |
|---|---|
| `PROJECT MAIN.sql` | Oracle DDL, sample DML, `MERGE`, analytical queries, sequences, and execution-plan examples |
| `sql Bank Customer Churn Prediction _lst.xlsx` | Workbook containing customer, churn, update, and column-description sheets |
| `Relations.pdd` | PL/SQL Developer diagram metadata for the two related customer tables |

## Data model

The schema has three tables. `CUSTOMER_INFO` stores customer demographics; `CUSTOMER_CHURN_INFO` stores customer, account, and churn attributes; `UPDATED_LIST` stages incoming churn records for synchronization. The first two tables are related one-to-one by `customer_id`. `UPDATED_LIST` has a primary key but no foreign key.

```mermaid
erDiagram
    CUSTOMER_INFO ||--|| CUSTOMER_CHURN_INFO : "customer_id (PK/FK)"
    UPDATED_LIST {
        NUMBER customer_id PK
        NUMBER credit_score
        NUMBER tenure
        NUMBER balance
        NUMBER products_number
        NUMBER credit_card
        NUMBER active_member
        NUMBER estimated_salary
        NUMBER churn
    }
    CUSTOMER_INFO {
        NUMBER customer_id PK
        VARCHAR2 name
        VARCHAR2 surname
        CHAR gender
        NUMBER age
        VARCHAR2 job
        VARCHAR2 marital
        VARCHAR2 education
        VARCHAR2 country
    }
    CUSTOMER_CHURN_INFO {
        NUMBER customer_id PK, FK
        NUMBER credit_score
        NUMBER tenure
        NUMBER balance
        NUMBER products_number
        NUMBER credit_card
        NUMBER active_member
        NUMBER estimated_salary
        NUMBER churn
        NUMBER max_cre_amount
    }
```

`CUSTOMER_CHURN_INFO.customer_id` references `CUSTOMER_INFO.customer_id` with `ON DELETE CASCADE`. Consequently, a customer record must exist before a corresponding churn record can be inserted.

## Data flow

```mermaid
flowchart LR
    X[Workbook] --> C[CUSTOMER_INFO]
    X --> H[CUSTOMER_CHURN_INFO]
    X --> U[UPDATED_LIST]
    U -->|Find missing customer IDs| C
    C -->|Satisfy foreign key| M[MERGE]
    U --> M
    M -->|Update matching IDs; insert new churn rows| H
    C --> A[Analytical queries]
    H --> A
```

## Query inventory

The script contains **26 analytical query versions** across task labels 5–17. These are query statements, not 26 distinct business questions: several tasks show alternative SQL implementations. Task 14 is split into two separate analyses.

| Task | Query versions | Purpose and actual behavior |
|---|---:|---|
| 5 | 3 | Count churned customers by gender and show each gender's share of all churned customers. This is not the churn rate within each gender. |
| 6 | 3 | Rank non-churned customers by salary and return positions 2–4, excluding the single lowest-ranked row. |
| 7 | 3 | Count churned customers by country and return the highest-ranked countries. The `DENSE_RANK` and `WITH TIES` variants can return more than 10 rows when ranks tie. |
| 8 | 3 | Rank churned customers by account balance and return ranks up to 10. The `DENSE_RANK` version can include ties; the `ROW_NUMBER` and `FETCH FIRST` versions cap the result at 10 rows. The SQL ranks `balance`, not a separate card-balance field. |
| 9 | 1 | Apply `RANK` to customers ordered by estimated salary, descending. Equal salaries share a rank and leave gaps in subsequent ranks. |
| 10 | 1 | Apply `DENSE_RANK` to customers ordered by balance, descending. Equal balances share a rank without gaps. |
| 11 | 2 | Number customers by age within each country. The first version joins both tables and sorts the output; the second ranks demographic rows only. |
| 12 | 2 | Use `LAG` to compare each balance with the previous row. The versions use different sort directions and different first-row defaults. |
| 13 | 1 | Use `LEAD` to compare each salary with the next salary in ascending order. |
| 14 (1) | 2 | Rank active customers by tenure, descending: one `ROW_NUMBER` version and one version showing `RANK` and `DENSE_RANK`. |
| 14 (2) | 1 | Rank churned customers by balance within each country using `DENSE_RANK`. |
| 15 | 2 | Use `LAG` to compare credit scores. The first orders by customer ID; the alternative orders by tenure. |
| 16 | 1 | Return the three highest-balance customers in each country. It includes all customers, not only churned customers. |
| 17 | 1 | Use `LEAD` to compare product counts for consecutive customer IDs; it does not sort customers by product count. |
| **Total** | **26** | Analytical query statements, including alternative implementations. |

### Overall SQL query count

For counting purposes, the inventory treats each top-level `SELECT` or `WITH` query as one query and does not count nested subqueries separately:

- **26** analytical query statements in tasks 5–17.
- **13** supporting `SELECT`/`WITH` statements for row locking, missing-customer lookup, table inspection, execution-plan display, and metadata inspection.
- **2** additional query expressions embedded in other commands: the `INSERT ... SELECT` source and the `SELECT` analyzed by `EXPLAIN PLAN`.
- **41 SELECT/WITH query expressions in total**, including those two embedded expressions.

The script also contains schema and data-management statements; these are not included in the query total. It defines 3 tables, 7 secondary indexes, and 3 sequences, and includes `INSERT`, `MERGE`, `UPDATE`, and `DELETE` operations.

## Constraints and indexes

The DDL defines primary keys for all three tables, a foreign key from `CUSTOMER_CHURN_INFO` to `CUSTOMER_INFO`, and checks for gender, age, marital status, education, credit score, tenure, balance, product count, and binary flags. `max_cre_amount` is added later with an additional non-negative-value check.

Secondary indexes in the script:

| Index | Columns | Intended use |
|---|---|---|
| `idx_cust_country_gender` | `CUSTOMER_INFO(country, gender)` | Combined country and gender filters |
| `idx_cust_age` | `CUSTOMER_INFO(age)` | Age filtering and ordering |
| `idx_churn_flag` | `CUSTOMER_CHURN_INFO(churn)` | Churn filtering |
| `idx_active_member` | `CUSTOMER_CHURN_INFO(active_member)` | Active-member filtering |
| `idx_salary` | `CUSTOMER_CHURN_INFO(estimated_salary)` | Salary ordering and filtering |
| `idx_balance` | `CUSTOMER_CHURN_INFO(balance)` | Balance ordering and filtering |
| `idx_churn_balance` | `CUSTOMER_CHURN_INFO(churn, balance DESC)` | Churn-filtered balance ranking |

Index use and runtime depend on the Oracle optimizer, data volume, statistics, and execution environment. Timing and byte figures in SQL comments are observations from that script, not benchmark guarantees.

## Workbook notes

The workbook contains four sheets:

| Sheet | Observed contents |
|---|---|
| `Customer_info` | Demographic data. Customer IDs are present in column A, but the first-row header for `customer_id` is missing. |
| ` Customer_churn_info` | Churn and financial data. The sheet name starts with a space. |
| `updated_list` | Staging data with the same churn-related columns. |
| `TABLE_COLUMN_COMMENTS` | Azerbaijani-language descriptions of dataset columns; not a data-import sheet. |

Correct the missing `customer_id` header and account for the leading space in the second sheet name when importing. Confirm column mappings and data types before loading the workbook into Oracle.

## Running the project

The project targets Oracle SQL. Some examples use `FETCH FIRST ...` syntax, which requires Oracle 12c or later; use the provided `ROWNUM` alternative when working with older versions.

Recommended order:

1. Review `PROJECT MAIN.sql` and create the three tables, constraints, indexes, and sequences in an Oracle schema.
2. Import workbook data into `CUSTOMER_INFO`, `CUSTOMER_CHURN_INFO`, and `UPDATED_LIST`, after resolving the workbook issues above.
3. Check that every ID in `UPDATED_LIST` exists in `CUSTOMER_INFO` before running the merge. The script includes an example that inserts placeholder demographic values for missing IDs; review those rows rather than treating the placeholders as verified customer data.
4. Run the `MERGE` section to update matching churn records and insert non-matching records.
5. Run the analytical tasks individually. Use `EXPLAIN PLAN` and `DBMS_XPLAN.DISPLAY` to inspect plans instead of assuming an index will be selected.

### Important execution warning

Do not run the entire SQL file as a single batch without reviewing it. It contains two broad `DELETE ... WHERE 1=1` statements that remove every row from `CUSTOMER_CHURN_INFO` and `UPDATED_LIST`. The table-inspection and DML section also has missing statement terminators near those deletes, so that section needs correction before batch execution. The script includes `ALTER TABLE` statements and is not designed to be rerun unchanged after the schema has already been created.

## Oracle objects

| Object type | Count | Details |
|---|---:|---|
| Tables | 3 | `CUSTOMER_INFO`, `CUSTOMER_CHURN_INFO`, `UPDATED_LIST` |
| Secondary indexes | 7 | Listed above; primary-key indexes are created by Oracle constraints |
| Sequences | 3 | `SEQ_TRANSACTION_ID`, `SEQ_AUDIT_ID`, `SEQ_LOAN_ID` |

The sequences are examples of ID generators. The script does not define transaction-log, audit-log, or loan-application tables that consume them.

## Scope and limitations

This is a SQL schema and analytics exercise, not a trained churn-prediction model. It does not include model training, validation, or prediction code. The analytical results depend on the imported data and should not be interpreted as production banking decisions.
