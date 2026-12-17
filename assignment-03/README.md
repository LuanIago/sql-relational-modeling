# 📚 Assignment 03 — SQL Data Manipulation and Database Maintenance

## 📖 About the Project

This repository contains the third assignment developed for the **SQL and Relational Modeling** course.

The project focuses on **data manipulation, database maintenance, schema evolution, and operational management** using **SQLite** inside a **Jupyter Notebook** with **Python** (`sqlite3` and `pandas`).

The activities consist of **16 self-contained exercises** organized around two distinct real-world systems: **Farmácia VidaPlus** (a pharmaceutical inventory management platform) and **StreamCast** (a podcast streaming service). Throughout the assignment, several database administration tasks were performed, including data insertion, bulk insertion, conditional updates, safe deletions, schema modifications, table restructuring, maintenance routines, and retention policies.

The objective was to practice how relational databases evolve over time, how business requirements affect existing structures, and how SQL can be used to safely maintain data consistency during daily operations.

---

## 🎯 Main Objectives

- Perform single and bulk data insertion operations (`INSERT`)
- Update records safely according to business rules (`UPDATE`)
- Remove obsolete, duplicated, or out-of-retention records (`DELETE`)
- Modify database schemas through table evolution (`ALTER TABLE`)
- Restructure and migrate tables when constraints change (`CREATE TABLE` + `INSERT INTO ... SELECT` + `DROP TABLE`)
- Differentiate between clearing table records (`DELETE`) and decommissioning tables (`DROP TABLE`)
- Apply conditional classification logic using `CASE` expressions
- Execute dynamic date-based filtering and maintenance routines (`date()`, `strftime()`)
- Validate data changes with `SELECT` queries displayed via `pandas`

---

## 🛠️ Technologies Used

- **SQL (SQLite)**
- **Python** (`sqlite3` and `pandas`)
- **Jupyter Notebook**
- **Relational Databases**

---

## 🧠 Concepts Practiced

### Data Manipulation (DML)
- `INSERT INTO` (single and bulk inserts)
- `UPDATE` with conditional `WHERE` filters and `CASE` expressions
- `DELETE` (targeted, conditional, and full-table cleanup)

### Schema Evolution & Restructuring (DDL)
- `CREATE TABLE` and `DROP TABLE IF EXISTS`
- `ALTER TABLE` (`ADD COLUMN` / `DROP COLUMN`)
- Table migration (`medicamentos` → `medicamentos_v2`) preserving foreign key relationships

### Database Maintenance & Date Logic
- Data cleanup and periodic retention policies
- Dynamic date calculations (`date('now', '-2 years')`, `date('now', '-6 months')`, `date('now', '-3 years')`)
- Date formatting and filtering (`strftime('%Y-%m', data_cancelamento)`)
- Safe pre-deletion counting (`SELECT COUNT(*)`) before executing `DELETE`

---

## 🗂️ Business Scenarios & Database Structure

### System A — Farmácia VidaPlus

A pharmaceutical inventory environment with 4 tables:

| Table | Purpose |
| :--- | :--- |
| **`medicamentos`** | Catalog of medications (`id`, `nome`, `categoria`, `preco`, `fabricante`) — later restructured into **`medicamentos_v2`** adding mandatory `principio_ativo`. |
| **`fornecedores`** | Registered suppliers (`id`, `razao_social`, `cnpj`, `cidade`, `estado`), including an accidental duplicate (`id = 17`) removed during auditing. |
| **`lotes_estoque`** | Stock lots (`id`, `medicamento_id`, `fornecedor_id`, `quantidade`, `status`, `data_validade`) linked to medications and suppliers. |
| **`promocoes_temporarias`** | Temporary monthly marketing promotions (`id`, `medicamento_id`, `desconto_percentual`, `data_inicio`, `data_fim`). |

### System B — StreamCast

A podcast streaming platform with 4 tables:

| Table | Purpose |
| :--- | :--- |
| **`podcasts`** | Podcast catalog (`id`, `titulo`, `categoria`, `total_reproducoes`, `faixa_audiencia`). |
| **`episodios`** | Episodes per podcast (`id`, `podcast_id`, `titulo`, `data_lancamento`, `status`). |
| **`inscricoes`** | Subscriber enrollments (`id`, `assinante_id`, `podcast_id`, `data_inscricao`, `status`, `data_cancelamento`). |
| **`recomendacoes_temporarias`** | Auxiliary weekly recommendation table (`id`, `assinante_id`, `podcast_id`, `score`). |

---

## 📝 Exercises Covered

### System A — Farmácia VidaPlus (Exercises 1–8)
1. **New Medication Registration:** Inserted `Dipirona Sódica 500mg` from `LabVida` into `medicamentos`.
2. **Duplicate Supplier Removal:** Safely deleted duplicate record `id = 17` from `fornecedores` while keeping `id = 1` intact.
3. **Schema Evolution (`data_validade`):** Added the nullable `data_validade` column to `lotes_estoque` via `ALTER TABLE` and populated lot expiration dates with `CASE`.
4. **Generic Medication Price Adjustment:** Applied a bulk price update to the `genericos` category using `UPDATE` and formatted output without rounding.
5. **Expired Lot Status Update:** Updated expired `'ativo'` lots to `'vencido'` in `lotes_estoque` without affecting `'recolhido'` lots.
6. **End-of-Campaign Cleanup:** Emptied `promocoes_temporarias` using `DELETE` while preserving its structure for future campaigns.
7. **Promotion Table Decommissioning:** Permanently removed `promocoes_temporarias` using `DROP TABLE IF EXISTS`, documenting the difference from `DELETE`.
8. **Table Restructuring (`medicamentos_v2`):** Created `medicamentos_v2` with the mandatory `principio_ativo` column, migrated records from `medicamentos` using `'a definir'`, dropped the old table, and recreated `lotes_estoque` referencing `medicamentos_v2`.

### System B — StreamCast (Exercises 9–16)
9. **Bulk Episode Registration:** Inserted four new episodes for `Vozes da Floresta` (`id = 12`) in a single `INSERT` statement.
10. **Episode Title Correction:** Fixed a typo in episode `id = 287` (`Como começar na jardinagem`) with a targeted `UPDATE`.
11. **Automatic Episode Publication:** Promoted past-due `'rascunho'` episodes to `'publicado'` without altering `'arquivado'` or future episodes.
12. **Unstable Period Cleanup:** Deleted `'cancelada'` subscriptions from Q1 2025 using `strftime('%Y-%m', data_cancelamento) BETWEEN '2025-01' AND '2025-03'`.
13. **Audience Tier Classification:** Populated `faixa_audiencia` across all podcasts (`'nicho'`, `'medio'`, `'popular'`) in one `UPDATE` using `CASE`.
14. **Retention Policy (Count & Delete):** Counted (`total_a_remover`) and deleted subscriptions canceled more than 2 years ago using `date('now', '-2 years')`.
15. **Recommendation Table Lifecycle:** Emptied `recomendacoes_temporarias` with `DELETE` (end of cycle) and then permanently removed it with `DROP TABLE` (decommissioning).
16. **Quarterly Maintenance Routine:** Executed a 3-step routine: inserted podcast `Cidades Invisíveis`, archived `'rascunho'` episodes older than 6 months, and deleted subscriptions canceled more than 3 years ago.

---

## 📂 Folder Structure

```text
assignment-03/
├── README.md
└── Teste de Performance 3.ipynb
```

---

## 🚀 Learning Outcomes

By completing this assignment, the following skills were reinforced:

- Practical DML (`INSERT`, `UPDATE`, `DELETE`) and DDL (`CREATE`, `ALTER`, `DROP`) workflows in SQLite
- Safely evolving schemas and migrating tables with foreign key dependencies
- Choosing accurately between emptying a table (`DELETE`) and removing it (`DROP TABLE`)
- Applying conditional business logic with `CASE` and dynamic date expressions in SQL
- Verifying operational SQL changes inside Jupyter Notebook with `pandas`

---

## 👨‍💻 Author

Developed by **Luan Marques** as part of the SQL and Relational Modeling coursework.
