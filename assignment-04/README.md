# 📚 Assignment 04 — Advanced SQL Queries, Relational Modeling, and Database Normalization

## 📖 About the Project

This repository contains the fourth assignment developed for the **SQL and Relational Modeling** course.

The project is split into two strategic phases: **Advanced SQL Queries** and an end-to-end **Relational Database Design Project**. Originally authored for Deepnote/DuckDB, the implementation in this repository runs locally using **SQLite** inside a **Jupyter Notebook** with **Python** (`sqlite3` and `pandas`), simulating real-world backend workflows where raw, unconstrained datasets imported from CSV files must be audited, queried, and transformed into properly structured relational tables.

- **Phase A — Queries (Exercises 1–12):** Explores two distinct domains—**Biblioteca Municipal** (municipal library system) and **Liga de Futebol** (football league system)—covering DDL with constraints, data migrations, anti-joins, multi-alias joins, self-joins, `UNION ALL` aggregations, conditional updates, and debugging faulty SQL grouping logic.
- **Phase B — Modeling Project (Exercises 13–16):** Walks through a full database engineering lifecycle to transition a denormalized artisanal marketplace spreadsheet (**Feito à Mão Marketplace**) into a normalized transactional schema adhering to **1NF**, **2NF**, and **3NF**.

---

## 🎯 Main Objectives

- **Migrate and Restructure Raw Data:** Transform unconstrained datasets loaded from CSV files via `pandas` into properly typed SQLite tables with structural constraints.
- **Implement Robust Constraints:** Enforce data integrity across entities using `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, and `CHECK`.
- **Write Complex Joins:** Formulate queries using `INNER JOIN`, `LEFT JOIN` (including anti-joins to isolate unlinked records), multiple table aliases, and `SELF-JOIN`.
- **Perform Aggregations & Set Operations:** Combine and analyze dual-role match data using `UNION ALL`, `GROUP BY`, `SUM`, and `COUNT`.
- **Debug Legacy SQL Queries:** Identify and fix misplaced aggregation filters (`WHERE` vs. `HAVING`), incomplete `GROUP BY` clauses, false positives from `LEFT JOIN` + `COUNT(*)`, and inverted sorting.
- **Design Normalized Architectures:** Model entities, cardinalities (`1:1`, `1:N`, `N:N`), and associative tables from business requirements.
- **Eliminate Systematic Redundancy:** Resolve **1NF**, **2NF**, and **3NF** violations present in flat-file spreadsheets.
- **Preserve Historical Pricing:** Capture point-in-time transaction prices (`preco_unitario`) independently from mutable catalog prices (`preco_base`).

---

## 🛠️ Technologies Used

- **SQL (SQLite)**
- **Python** (`sqlite3` and `pandas`)
- **Jupyter Notebook**
- **CSV Datasets** (loaded via `pandas.read_csv()` and `.to_sql()`)

---

## 🧠 Concepts Practiced

### Relational Modeling & Schema Design
- Entity definition and separation of concerns
- Cardinality mapping (`1:1`, `1:N`, and `N:N` associative tables)
- Composite primary keys and `UNIQUE` / `NOT NULL` / `CHECK` constraints

### Advanced Query Design & Computations
- Multi-table joins using distinct aliases (`times` referenced as player team, home team, and away team)
- Anti-join patterns (`LEFT JOIN` + `WHERE ... IS NULL`)
- Combining home/away match perspectives with `UNION ALL`
- Self-referencing combinations (`SELF-JOIN` with `j1.id < j2.id`)

### Database Maintenance & Data Mutations
- Schema evolution with `ALTER TABLE ... ADD COLUMN`
- Conditional updates using `CASE` and `WHERE`
- Simultaneous multi-row `INSERT` statements

### Normalization Engineering
- **First Normal Form (1NF):** Eliminating multi-valued cells (`categorias` separated by `;`).
- **Second Normal Form (2NF):** Removing partial functional dependencies by separating order headers (`pedidos`) from line items (`itens_pedidos`).
- **Third Normal Form (3NF):** Removing transitive dependencies by extracting `clientes`, `vendedores`, and `contas_bancarias` into dedicated tables.

---

## 🗂️ Business Scenarios & Exercises Covered

### Phase A — Queries (Exercises 1–12)

#### System 1: Biblioteca Municipal (`autores.csv`, `livros.csv`, `membros.csv`, `emprestimos.csv`)
1. **Employee Table (`funcionarios`):** Created a constrained table from scratch, inserted 4 employees, and queried ordered by `data_admissao DESC`.
2. **Catalog Migration (`livros_catalogo`):** Created a structured version of `livros` with `PRIMARY KEY`, `NOT NULL`, and `FOREIGN KEY (autor_id) REFERENCES autores(id)`, migrating all records.
3. **Catalog Listing (`INNER JOIN`):** Joined `livros_catalogo` and `autores` to list book title, author name, and publication year.
4. **Never-Borrowed Books (Anti-Join):** Used `LEFT JOIN` between `livros_catalogo` and `emprestimos` with `WHERE e.id IS NULL` (plus `INNER JOIN autores`) to identify uncirculated books.
5. **Genre Evolution & New Acquisitions:** Added the `genero` column via `ALTER TABLE`, populated values using `UPDATE` + `CASE`, and inserted two new books (`id` 12 and 13).
6. **Overdue Fine Adjustment:** Applied a 50% increase (`valor_multa * 1.5`) to open loans (`data_devolucao_real IS NULL AND valor_multa > 0`).

#### System 2: Liga de Futebol (`times.csv`, `jogadores.csv`, `partidas.csv`, `gols.csv`)
7. **Detailed Goal Report:** Joined `gols`, `jogadores`, `partidas`, and `times` three times using aliases (`tj`, `tm`, `tv`) to show scorer, player team, home team, away team, and minute.
8. **Full Player Scoring Summary:** Used `LEFT JOIN` and `COUNT(g.id)` to list all 12 players, including those with `0` goals.
9. **Teammate Duos (`SELF-JOIN`):** Joined `jogadores` with itself (`j1.time_id = j2.time_id AND j1.id < j2.id`) to generate unique teammate pairs per club.
10. **Goal Difference Standings:** Used `UNION ALL` to unify home and away match statistics and calculate `gols_pro`, `gols_contra`, and `saldo` per team.
11. **Debugging Top Scorers Query:** Identified and fixed four SQL defects (`WHERE COUNT(*)` → `HAVING`, incomplete `GROUP BY`, `LEFT JOIN + COUNT(*)` → `INNER JOIN + COUNT(g.id)`, and ascending → descending `ORDER BY`).
12. **New Match Registration:** Inserted match `id = 11` (`Palmeiras 2x1 Corinthians`) and its 3 goals, then verified the insertion with an `INNER JOIN`.

### Phase B — Modeling Project (Exercises 13–16)

#### System 3: Feito à Mão Marketplace (`pedidos_planilha.csv`)
13. **Reflection & Entity Analysis:** Critiqued redundancy and 1NF violations in the original spreadsheet and identified 8 entities: `clientes`, `vendedores`, `contas_bancarias`, `produtos`, `categorias`, `pedidos`, `itens_pedidos`, and `produto_categorias`.
14. **Relationships & Keys:** Documented cardinalities (`1:1`, `1:N`, `N:N`), foreign key placement, composite keys, and historical price capture (`preco_unitario` in `itens_pedidos`).
15. **Normalization Analysis:** Explicitly pointed out spreadsheet violations in **1NF**, **2NF**, and **3NF** and explained how the proposed schema resolves each one.
16. **Physical Implementation & Verification:** Executed `CREATE TABLE` statements with all constraints (`PK`, `FK`, `UNIQUE`, `NOT NULL`, `CHECK`), inserted the normalized data reproducing all 6 original spreadsheet rows, and ran a verification `JOIN` aggregating item counts and order totals (`P001`–`P004`).

---

## 📂 Folder Structure

```text
assignment-04/
├── Assessment.ipynb
├── autores.csv
├── emprestimos.csv
├── gols.csv
├── jogadores.csv
├── livros.csv
├── membros.csv
├── partidas.csv
├── pedidos_planilha.csv
├── README.md
└── times.csv
```

> **Note:** The local SQLite database file (`meu_banco.db`) and the university documentation folder (`college_documentation/`) are excluded from version control via `.gitignore`. To reproduce the database locally, run the notebook cells from the top using the provided CSV files.

---

## 🚀 Learning Outcomes

By completing this assignment, the following skills were reinforced:

- Migrating raw CSV data into constrained relational tables in SQLite using Python (`pandas` + `sqlite3`)
- Writing advanced SQL queries involving anti-joins, multi-alias joins, self-joins, and `UNION ALL`
- Debugging aggregation, grouping, and sorting defects in SQL
- Modeling and normalizing real-world business requirements up to **3NF**
- Preserving immutable historical transaction values (`preco_unitario`) in e-commerce schemas

---

## 👨‍💻 Author

Developed by **Luan Marques** as part of the SQL and Relational Modeling academic coursework.
