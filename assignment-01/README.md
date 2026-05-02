# 🗄️ Assignment 01 — Introduction and Basic Modeling (SQL) 

## 📌 Overview

This assignment focuses on designing and implementing a relational database for an academic system. The project simulates a real-world scenario where a university needs to replace manual data management with a structured and reliable database solution.

The database was implemented using SQL in DuckDB, following best practices in relational modeling and data integrity.

---

## 🎯 Objective

The main goal is to design a consistent and normalized database structure that ensures:

- Data integrity
- Prevention of duplicate records
- Clear relationships between entities
- Enforcement of business rules through constraints

---

## 🧠 Concepts Applied

Throughout this assignment, the following database concepts were applied:

- Primary Keys (PK)
- Composite Primary Keys
- Foreign Keys (FK)
- Data integrity constraints
- `NOT NULL` and `UNIQUE` restrictions
- Relationship modeling (1:N)
- Database normalization (basic level)
- Business rules implementation in SQL

---

## 🧩 Database Structure

The system is composed of the following main entities:

- **Students (`alunos`)**
- **Teachers (`professores`)**
- **Subjects (`disciplinas`)**
- **Classes (`turmas`)**
- **Enrollments (`matriculas`)**

These entities are connected to ensure consistency and avoid invalid or duplicated data.

---

## 🔗 Relationships

- A student can enroll in multiple classes
- A class belongs to one subject
- A class is taught by one teacher
- An enrollment links a student to a class
- Each enrollment is unique (composite key)

---

## 🛠 Key Implementations

### 🔹 Data Integrity

- Use of `PRIMARY KEY` for unique identification
- Composite key in enrollments to prevent duplicates
- `FOREIGN KEY` to enforce valid relationships

### 🔹 Data Validation

- `NOT NULL` for required fields
- `UNIQUE` constraints for emails and subject names

### 🔹 Structure Design

- Separation of entities into normalized tables
- Clear organization of attributes and relationships
- Elimination of redundancy

---

## 🚀 What I Learned

- How to design relational databases from scratch
- How to apply constraints to enforce business rules
- The importance of data integrity in real systems
- How relationships between tables work in practice
- How SQL structure impacts system reliability

---

## 📌 Notes

This assignment represents a foundational step in database design.  
It focuses on structure and integrity rather than data manipulation.

Future assignments will expand on this with data insertion, queries, and more advanced operations.
