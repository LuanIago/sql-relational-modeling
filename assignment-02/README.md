# 📚 Assignment 02 — SQL Database Normalization and Relational Modeling

## 📖 About the Project

This repository contains the second assignment developed for the **SQL and Relational Modeling** course.

The project focuses on the process of **database normalization**, relational modeling, and data integrity using **SQLite** inside a **Jupyter Notebook** with **Python** (`sqlite3` and `pandas`).

The activities simulate a real-world scenario involving an online bookstore system with inconsistent and duplicated data coming from a raw CSV file (`CSV.csv`). The goal of the assignment is to transform raw and non-standardized data into a well-structured relational database model following normalization principles (1NF, 2NF, and 3NF) and relational database best practices.

Throughout the project, concepts such as entity separation, cardinality relationships (1:1, 1:N, N:N), integrity validation, normalization forms, and business rules were applied to ensure consistency, scalability, and reliability of the data model.

---

## 🎯 Main Objectives

- Understand and analyze the raw CSV dataset (`CSV.csv`)
- Identify entities, attributes, and redundancies
- Apply database normalization concepts (1NF, 2NF, and 3NF)
- Eliminate multi-valued fields, partial dependencies, and transitive dependencies
- Create relational database structures using SQL in SQLite
- Implement primary keys, composite keys, foreign keys, and `UNIQUE` constraints
- Model 1:1, 1:N, and N:N relationships (using associative tables)
- Validate business rules through SQL queries and `CHECK` constraints
- Query and display normalized tables inside Jupyter Notebook using `pandas`

---

## 🛠️ Technologies Used

- **SQL (SQLite)**
- **Python** (`sqlite3` and `pandas`)
- **Jupyter Notebook**
- **CSV dataset** (`CSV.csv`)
- **Relational Database Modeling**

---

## 🧠 Concepts Practiced

### Relational Modeling
- Entities, attributes, and associative tables
- Relational schemas and referential integrity
- Primary Key (`PRIMARY KEY`), Composite PK, Foreign Key (`FOREIGN KEY`), and `UNIQUE`

### Relationships
- **One-to-One (1:1):** `Books` ↔ `BookDetails`
- **One-to-Many (1:N):** `Publishers` → `Books`
- **Many-to-Many (N:N):** `Books` ↔ `Authors` (via `BookAuthors`), `Books` ↔ `Topics` (via `BookTopics`), and `Sales` ↔ `Books` (via `SaleBooks`)

### Normalization
- **First Normal Form (1NF):** Eliminating multi-valued columns (`author_names` and `book_topics`)
- **Second Normal Form (2NF):** Removing partial dependencies in composite-key structures (`Sales` and `SaleBooks`)
- **Third Normal Form (3NF):** Removing transitive dependencies (`publisher_city` isolated in `Publishers`)

### SQL Operations & Validation
- `CREATE TABLE`, `DROP TABLE IF EXISTS`, `ALTER TABLE`, `UPDATE`, `INSERT INTO`
- `SELECT`, `JOIN`, `WHERE`, and calculated fields (`price * quantity AS total_value`)
- Business rule validation queries and `CHECK` constraints

---

## 🗂️ Database Structure

The final normalized model is composed of **9 tables**:

| Table | Attributes & Constraints |
| :--- | :--- |
| **`Books`** | `book_id` (INT, PK), `title` (TEXT), `genre` (TEXT), `price` (DECIMAL(10, 2)), `isbn` (TEXT, UNIQUE), `publisher_id` (INT, FK → `Publishers`) |
| **`Authors`** | `author_id` (INT, PK), `author_name` (TEXT) |
| **`BookAuthors`** | `book_id` (INT, FK → `Books`), `author_id` (INT, FK → `Authors`), **Composite PK** (`book_id`, `author_id`) |
| **`BookDetails`** | `book_id` (INT, PK, FK → `Books`), `pages` (INT, `CHECK (pages > 0)`), `language` (TEXT), `format` (TEXT) |
| **`Topics`** | `topic_id` (INT, PK), `topic` (TEXT) |
| **`BookTopics`** | `book_id` (INT, FK → `Books`), `topic_id` (INT, FK → `Topics`), **Composite PK** (`book_id`, `topic_id`) |
| **`Publishers`** | `publisher_id` (INT, PK), `publisher_name` (TEXT), `publisher_city` (TEXT) |
| **`Sales`** | `sale_id` (INT, PK), `sale_date` (DATE), `sales_channel` (TEXT), `payment_method` (TEXT), `sale_status` (TEXT) |
| **`SaleBooks`** | `sale_id` (INT, FK → `Sales`), `book_id` (INT, FK → `Books`), `discount_percent` (DECIMAL(5, 2)), `quantity` (INT, `CHECK (quantity > 0)`), **Composite PK** (`sale_id`, `book_id`) |

---

## 📝 Exercises Covered

1. **Dataset Comprehension:** Loaded `CSV.csv` with `pandas`, mapped all columns into core entities (books, authors, publishers, sales), and identified N:N relationships.
2. **First Normal Form (1NF):** Identified multi-valued fields (`author_names`, `book_topics`) and separated topics into `Topics` and `BookTopics`.
3. **Books Table & Primary/Unique Keys:** Created `Books` with `book_id` (PK) and `isbn` (`UNIQUE`), validating duplicate-key rejection.
4. **Authors Table:** Created `Authors` and inserted unique author records from the dataset.
5. **Publishers Table (1:N):** Created `Publishers`, linked `publisher_id` as a FK in `Books`, and validated the relationship with `JOIN`.
6. **BookAuthors Associative Table (N:N):** Modeled the many-to-many relationship between books and authors using a composite primary key.
7. **Sales Structure:** Created `Sales` and justified keeping `price` inside `Books` to preserve price integrity across the catalog.
8. **Second Normal Form (2NF):** Split `Sales` and `SaleBooks` to eliminate partial dependencies and calculated `total_value` dynamically using `price * quantity`.
9. **Third Normal Form (3NF):** Added `publisher_city` to `Publishers` via `ALTER TABLE` to eliminate the transitive dependency from `Books`.
10. **BookDetails Table (1:1):** Isolated technical details (`pages`, `language`, `format`) in `BookDetails` referencing `Books(book_id)` as both PK and FK.
11. **Business Rules & Validation:** Wrote validation queries to detect invalid quantities (`quantity <= 0`) and page counts (`pages <= 0`), and demonstrated future enforcement with `CHECK` constraints.
12. **Final Model Evaluation:** Documented all 9 tables, keys, normal forms applied, and business rules.

---

## 📌 Business Rules

- A book can have one or more authors, and an author can write multiple books.
- A publisher can publish multiple books, while each book belongs to a single publisher.
- A sale can contain multiple books, and a book can appear in multiple sales.
- Duplicate book identifiers (`book_id` and `isbn`) are prevented.
- Sold quantity (`quantity`) must be greater than zero.
- Book page count (`pages`) must be greater than zero.
- Total sale item value is calculated as `price * quantity`.

---

## 📂 Folder Structure

```text
assignment-02/
├── CSV.csv
├── Dicionário de dados.pdf
├── README.md
└── Teste de Performance 2.ipynb
```

---

## 🚀 Learning Outcomes

By completing this assignment, the following skills were reinforced:

- Exploratory analysis of raw CSV datasets using `pandas`
- Practical application of 1NF, 2NF, and 3NF in relational database modeling
- Designing 1:1, 1:N, and N:N relationships in SQLite
- Enforcing data consistency with `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, and `CHECK` constraints
- Writing validation and analytical `JOIN` queries in a local Jupyter Notebook environment

---

## 👨‍💻 Author

Developed by **Luan Marques** as part of the SQL and Relational Modeling coursework.
