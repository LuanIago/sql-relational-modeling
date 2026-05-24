# 📚 Assignment 02 — SQL Database Normalization and Relational Modeling

## 📖 About the Project

This repository contains the second assignment developed for the **SQL and Relational Modeling** course.

The project focuses on the process of **database normalization**, relational modeling, and data integrity using **SQL** with **DuckDB** inside the **Deepnote** environment.

The activities simulate a real-world scenario involving an online bookstore system with inconsistent and duplicated data coming from CSV files. The goal of the assignment is to transform raw and non-standardized data into a well-structured relational database model following normalization principles and relational database best practices.

Throughout the project, concepts such as entity separation, relationships, integrity validation, normalization forms, and business rules were applied to ensure consistency, scalability, and reliability of the data model.

---

## 🎯 Main Objectives

- Understand and analyze raw CSV datasets
- Identify entities, attributes, and relationships
- Apply database normalization concepts
- Eliminate redundancies and inconsistencies
- Create relational database structures using SQL
- Implement primary and foreign keys
- Model 1:1, 1:N, and N:N relationships
- Improve data integrity and organization
- Apply business rules and validation queries
- Practice relational database design using DuckDB

---

## 🛠️ Technologies Used

- SQL
- DuckDB
- Deepnote
- CSV datasets
- Relational Database Modeling

---

## 🧠 Concepts Practiced

### Relational Modeling

- Entities and attributes
- Relational schemas
- Database organization
- Referential integrity

### Database Constraints

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL

### Relationships

- One-to-One (1:1)
- One-to-Many (1:N)
- Many-to-Many (N:N)

### Normalization

- First Normal Form (1NF)
- Second Normal Form (2NF)
- Third Normal Form (3NF)
- Functional dependencies
- Elimination of redundancy

### SQL Operations

- CREATE TABLE
- INSERT INTO
- SELECT
- JOIN operations
- Validation queries

### Data Integrity

- Integrity validation
- Business rules
- Consistency checks
- Structured relational design

---

## 🗂️ Database Structure

The normalized model includes relational structures such as:

- Books
- Authors
- Publishers
- BookAuthors
- Sales / Stock
- BookDetails

These tables were organized to guarantee proper relationships, avoid duplicated information, and improve scalability for future analytical operations.

---

## 📌 Business Rules

The project also includes validation strategies and business rules designed to maintain database consistency, such as:

- Preventing duplicated book records
- Validating positive prices and quantities
- Ensuring relationship consistency between entities
- Avoiding orphan records
- Preserving referential integrity

---

## 🚀 Learning Outcomes

By completing this assignment, the following skills were reinforced:

- Relational database design
- SQL table creation and manipulation
- Database normalization techniques
- Data consistency analysis
- Referential integrity implementation
- Real-world database organization strategies

---

## 👨‍💻 Author

Developed by **Luan Marques** as part of the SQL and Relational Modeling coursework.
