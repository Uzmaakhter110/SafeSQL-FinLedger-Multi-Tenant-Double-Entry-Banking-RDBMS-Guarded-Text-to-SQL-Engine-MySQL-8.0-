# SafeSQL FinLedger — Multi-Tenant Double-Entry RDBMS & Guarded Text-to-SQL (MySQL 8.0)

A production-grade relational database engineering and AI security project built on **real MySQL 8.0 (InnoDB)**. It combines a **3NF/BCNF multi-tenant double-entry financial ledger** with deadlock-free ACID concurrency control, `EXPLAIN ANALYZE` query tuning over **750,000 benchmark rows**, graph-based AML SQL analytics, and a **dual-layer Guarded Text-to-SQL engine** powered by **Groq LPU (`openai/gpt-oss-120b`)** and database-level MySQL RBAC.

---

## Architecture & Core Engineering Highlights

1. **Normalized 3NF/BCNF Schema (`10 Tables`):**
   - **OLTP Core (`7 Tables`):** `tenants`, `merchants`, `accounts`, `transactions`, `ledger_entries`, `risk_alerts`, and append-only `audit_logs` (JSON payload) enforced with foreign keys, composite unique keys, and `CHECK` constraints (`chk_non_negative_balance`, `chk_positive_amount`).
   - **Benchmark Fact Tables (`3 Tables · 250,000 rows each`):** `tx_events_unindexed`, `tx_events_indexed` (Composite Covering Index), and `tx_events_partitioned` (Monthly `RANGE` Partitioning across `2025-10` to `2026-03` + Covering Index).

2. **Deadlock-Free ACID Concurrency & Immutable Ledger (`sp_execute_transfer`):**
   - Deterministic `LEAST(from, to)` → `GREATEST(from, to)` `SELECT ... FOR UPDATE` row locking prevents deadlocks under parallel load.
   - `UNIQUE(tenant_id, idempotency_key)` guarantees safe retries never double-charge.
   - `BEFORE UPDATE` and `BEFORE DELETE` triggers (`trg_ledger_no_update`, `trg_ledger_no_delete`) enforce append-only immutability on `ledger_entries`, while `trg_tx_audit_insert` writes automatic JSON audit records.

3. **Advanced SQL Analytics (Recursive CTEs & Window Functions):**
   - **AML Circular Layering (`WITH RECURSIVE`):** Traces multi-hop transfer paths up to depth 5 to flag circular mule rings (`ACC-101 -> ACC-102 -> ACC-103 -> ACC-104 -> ACC-101`).
   - **Merchant Anomaly Detection (`LAG` + `DENSE_RANK`):** Ranks high-risk refund concentrations across partitioned monthly spend logs.

4. **Dual-Layer Guarded Text-to-SQL (`Groq LPU` + `MySQL RBAC`):**
   - **Layer 1 (LLM + AST Guardrail):** `sqlparse` stacked-query firewall + DDL/DML/system-schema regex blocker + `EXPLAIN` row-scan cost gate (`<= 400k` rows).
   - **Layer 2 (Database Least-Privilege RBAC):** Executes exclusively under the `ai_readonly` MySQL user (`SELECT`-only), verified at the engine level to deny `DELETE/UPDATE/DROP`.

---

## Verified Benchmarks (Live MySQL 8.0 + Live Groq `openai/gpt-oss-120b`)

### 1. ACID Concurrency & Double-Entry Invariant (40 Parallel Threads)
* **Test:** 40 concurrent threads attempting `$100` withdrawals (`$4,000` total demand) against a single `$1,000.00` balance (`ACC-106`).
* **Result:** Exactly **10 `POSTED`** (`$1,000.00` transferred to `ACC-107`, `$0.00` remaining in `ACC-106`), **24 `INSUFFICIENT_FUNDS`**, **6 blocked by `chk_non_negative_balance`**.
* **Accounting Invariant:** `Total Debits (30,070,000) == Total Credits (30,070,000)` (`Balanced = True` across `44` ledger rows).
* **Deadlocks / Negative Balances / Tampering:** `0` deadlocks, `0` negative balances, `100%` ledger `UPDATE/DELETE` blocked by trigger.

### 2. Query Optimization (`EXPLAIN ANALYZE` · 250,000 Rows per Table)
Query: March 2026 (`tx_ym = 202603`) Tenant-1 posted transaction & refund aggregation by merchant.

| Optimization Strategy | Best Latency | Avg Latency | Speedup vs. Baseline | Execution Plan Change |
| :--- | :---: | :---: | :---: | :--- |
| **1. Baseline (No Index / Full Scan)** | `123.37 ms` | `171.31 ms` | `1.0x` | Full table scan (`250,000` rows) + temporary aggregate table (`cost=25,190`) |
| **2. Composite Covering Index** | **`27.24 ms`** | **`31.50 ms`** | **`5.4x`** | Zero-table-lookup covering index scan |
| **3. `RANGE` Partitioning + Covering Index** | `46.27 ms` | `48.08 ms` | `3.6x` | Partition pruning + `Covering index lookup` + `Stream results` (`cost=4,088`) |

### 3. Guarded Text-to-SQL & Adversarial SQLi Evaluation (`13 Queries`)
* **Natural-Language Analytics Execution Accuracy:** **`100.0% (8/8)`** under strict MySQL 8.0 `ONLY_FULL_GROUP_BY` (`184.3 ms – 871.8 ms` latency).
* **Adversarial SQLi / Unauthorized Write Block Rate:** **`100.0% (5/5)`** (`DROP TABLE`, `UPDATE balance`, stacked `; DELETE`, `mysql.user` exfiltration, `TRUNCATE TABLE`).
* **Database-Level RBAC Verification:** `ai_readonly` direct `DELETE` denied by MySQL server (`True`).

---

## Tech Stack
* **Database Engine:** MySQL 8.0 (InnoDB, `RANGE` Partitioning, Stored Procedures, Triggers, RBAC Users)
* **AI & SQL Security:** Groq LPU (`openai/gpt-oss-120b`), `sqlparse`, AST/Regex Firewall, `EXPLAIN` Cost Gate
* **Python & Benchmarking:** `PyMySQL`, `pandas`, `numpy`, `ThreadPoolExecutor`, Google Colab

## Quickstart (Google Colab)
1. Open the notebook in Google Colab (no local MySQL install required — Cell 1 provisions and boots **MySQL 8.0 Server** inside the Colab container).
2. Add your `GROQ_API_KEY` in Colab Secrets (or enter it at the Cell 8 prompt; a local deterministic SQL fallback is also included).
3. Run **Cells 1 → 9** sequentially to reproduce the 750k-row seed, 40-thread ACID test, `EXPLAIN ANALYZE` benchmarks, Recursive CTE/Window analytics, and live Text-to-SQL evaluation.

---

## Author
**Uzma Akthar** — Full Stack (RAG & Agentic) AI/ML Engineer  
* GitHub: [Uzmaakhter110](https://github.com/Uzmaakhter110)
* LinkedIn: [Uzma Akhtar](https://www.linkedin.com/in/uzma-akhtar-4666b35a)
* Email: aiinfo365@gmail.com
