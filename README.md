🇧🇷 [Português](README.pt-br.md) | 🇺🇸 English

# 🗄️ SQL & Relational Modeling

This repository gathers all four assignments developed during the **SQL and Relational Modeling** course, focusing on database design, normalization, data manipulation, and analytical SQL queries.

## 🎯 Objective

The goal of this repository is to build a strong foundation in relational databases—understanding how to model business rules, normalize raw data, enforce integrity constraints, and write reliable SQL queries from basic CRUD operations to complex joins and aggregations.

---

## 📚 Topics Covered

Throughout the four assignments, the following concepts were practiced:

- Relational database fundamentals: tables, rows, columns, entities, and attributes
- Data modeling and cardinality mapping (`1:1`, `1:N`, `N:N` associative tables)
- Constraints and data integrity (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK`)
- Data normalization (**1NF**, **2NF**, and **3NF**) and schema restructuring
- DDL and DML operations (`CREATE`, `ALTER`, `DROP`, `INSERT`, `UPDATE`, `DELETE`)
- Conditional logic (`CASE`) and dynamic date filtering (`date()`, `strftime()`)
- Advanced querying: `INNER JOIN`, `LEFT JOIN` (anti-joins), `SELF-JOIN`, multi-alias joins, and `UNION ALL`
- Debugging SQL aggregations (`WHERE` vs. `HAVING`, `GROUP BY`, `COUNT`)

---

## 📂 Repository Structure

Each assignment folder contains its own `README.md` with detailed documentation, business scenarios, and internal files:

```text
.
├── assignment-01/
├── assignment-02/
├── assignment-03/
├── assignment-04/
├── .gitignore
├── LICENSE
├── README.md
├── README.pt-br.md
└── requirements.txt
```

| Folder | Focus |
| :--- | :--- |
| [`assignment-01/`](./assignment-01) | Introduction and Basic Modeling |
| [`assignment-02/`](./assignment-02) | SQL Database Normalization and Relational Modeling |
| [`assignment-03/`](./assignment-03) | SQL Data Manipulation and Database Maintenance |
| [`assignment-04/`](./assignment-04) | Advanced SQL Queries, Relational Modeling, and Database Normalization |

---

## 🚀 Status

**Completed** — All four course assignments have been finished and documented.

---

## 🛠️ Technologies Used

- **SQL (SQLite)**
- **Python** (`sqlite3` and `pandas`)
- **Jupyter Notebook**
- **Relational Database Modeling**

---

## ▶️ How to Run Locally

1. Clone this repository and create a virtual environment:
   ```bash
   python -m venv env
   ```
2. Activate the environment and install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the desired assignment folder and run its notebook from the top.

---

## 📌 Notes

This repository focuses on learning and practicing relational database fundamentals. Local virtual environments (`env/`), generated SQLite database files (`.db`), and college reference documents are ignored via `.gitignore`.
