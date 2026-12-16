# 🗄️ Assignment 01 — Introduction and Basic Modeling (SQL)

## 📌 Overview

This assignment focuses on designing and implementing a relational database for an academic system (SJ90). The project simulates a real-world scenario where an institution needs to replace manual spreadsheet-based data management with a structured and reliable database solution.

The database was implemented using **SQLite** inside a **Jupyter Notebook** with **Python** (`sqlite3` and `pandas`), following best practices in relational modeling, data integrity, and constraint validation.

---

## 🎯 Objective

The main goal is to design a consistent and normalized database structure that ensures:

- Data integrity across all entities
- Prevention of duplicate records
- Clear relationships between tables (1:N and N:M via associative table)
- Enforcement of business rules through SQL constraints
- Practical validation of constraints using test insertions

---

## 🧠 Concepts Applied

Throughout this assignment, the following database concepts were applied:

- Primary Keys (PK)
- Composite Primary Keys
- Foreign Keys (FK) and referential integrity
- Data integrity constraints (`NOT NULL` and `UNIQUE`)
- Relationship modeling and chained foreign keys
- Basic database normalization (reorganizing flat spreadsheet fields into coherent entities)
- Business rules implementation in SQL
- Data insertion (`INSERT`) and query visualization (`SELECT`) via `sqlite3` and `pandas`

---

## 🧩 Database Structure

The system is composed of five main tables:

| Table | Attributes & Constraints |
| :--- | :--- |
| **`alunos`** | `id_aluno` (INTEGER, PK), `nome` (TEXT, NOT NULL), `email` (TEXT, UNIQUE, NOT NULL), `curso` (TEXT) |
| **`professores`** | `id_professor` (INTEGER, PK), `nome` (TEXT, NOT NULL), `email` (TEXT, UNIQUE, NOT NULL), `departamento` (TEXT) |
| **`disciplinas`** | `id_disciplina` (INTEGER, PK), `nome` (TEXT, UNIQUE, NOT NULL), `carga_horaria` (INTEGER), `area_conhecimento` (TEXT) |
| **`turmas`** | `id_turma` (INTEGER, PK), `id_disciplina` (INTEGER, FK), `id_professor` (INTEGER, FK), `semestre` (TEXT), `horario` (TEXT) |
| **`matriculas`** | `id_aluno` (INTEGER, FK), `id_turma` (INTEGER, FK), `nota` (REAL), `frequencia` (INTEGER), **Composite PK** (`id_aluno`, `id_turma`) |

---

## 🔗 Relationships

- A student (`alunos`) can enroll in multiple classes (`turmas`)
- A class (`turmas`) belongs to one subject (`disciplinas`)
- A class (`turmas`) is taught by one teacher (`professores`)
- An enrollment (`matriculas`) links a student to a class
- Each enrollment is unique (enforced by the composite key `id_aluno`, `id_turma`)

---

## 📝 Exercises Covered

1. **Composite Primary Key:** Modeled `matriculas` with a composite `PRIMARY KEY (id_aluno, id_turma)` to prevent duplicate enrollments.
2. **Foreign Keys:** Added `FOREIGN KEY` constraints to `matriculas` referencing `alunos` and `turmas`.
3. **NOT NULL Constraints:** Created `alunos` enforcing mandatory `nome` and `email` fields.
4. **UNIQUE Constraint:** Created `professores` ensuring unique and mandatory `email` values.
5. **Catalog Integrity:** Created `disciplinas` with `UNIQUE` and `NOT NULL` restrictions on the subject name.
6. **Multiple Foreign Keys:** Structured `turmas` linking to both `disciplinas` and `professores`.
7. **Complete Entity Definition:** Combined `PRIMARY KEY`, `NOT NULL`, and `UNIQUE` in the `alunos` table.
8. **Entity Reorganization (Normalization):** Transformed a flat spreadsheet structure into cohesive tables (`alunos`, `disciplinas`, and `matriculas`).
9. **Chained Relationships:** Implemented multi-table dependencies across `alunos`, `disciplinas`, `turmas`, and `matriculas`.
10. **Full Schema & Constraint Validation:** Built all five tables together and validated every rule using valid and intentionally invalid `INSERT` statements (checking `NOT NULL`, `UNIQUE`, composite PK, and `FOREIGN KEY` errors) alongside `SELECT` outputs via `pandas`.

---

## 🛠 Key Implementations

### 🔹 Data Integrity

- Use of `PRIMARY KEY` for unique identification across all tables
- Composite key in `matriculas` to prevent duplicate enrollments
- `FOREIGN KEY` constraints to enforce valid relationships and avoid orphan records

### 🔹 Data Validation

- `NOT NULL` for required fields (`nome`, `email`)
- `UNIQUE` constraints for emails and subject names
- Commented negative test cases in Exercise 10 documenting expected constraint failure errors (`NOT NULL constraint failed`, `UNIQUE constraint failed`, and `FOREIGN KEY` violations)

### 🔹 Structure Design & Execution

- Separation of entities into normalized tables
- Local database persistence created automatically upon running the notebook (`meu_banco.db`, ignored via `.gitignore`)
- Tabular query display inside the notebook using `pandas.read_sql_query()`

---

## 📂 Folder Structure

```text
assignment-01/
├── README.md
└── Teste de Performance 1.ipynb
```

---

## 🚀 What I Learned

- How to design relational databases from scratch using SQLite
- How to apply `PK`, `FK`, `NOT NULL`, and `UNIQUE` constraints to enforce business rules
- How to test and verify database integrity by attempting invalid insertions
- How chained relationships between tables work in practice
- How to run SQL queries locally in a Jupyter Notebook using Python (`sqlite3` and `pandas`)

---

## 📌 Notes

This assignment represents a foundational step in database design, focusing on schema structure, integrity constraints, and basic validation.  
Note that in `sqlite3`, all table creation and `INSERT` tests are persisted with `conn.commit()`. Future assignments will expand on this foundation with more advanced querying and manipulation operations.
