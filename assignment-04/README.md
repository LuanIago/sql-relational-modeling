# 📚 Assignment 04 — Advanced SQL Queries, Relational Modeling, and Database Normalization

## 📖 About the Project

This repository contains the fourth assignment developed for the **SQL and Relational Modeling** course.

The project is split into two strategic phases: **Advanced SQL Queries** and an end-to-end **Relational Database Design Project**. Using **SQL** with **DuckDB** inside the **Deepnote** environment, the assignment simulates real-world backend workflows where raw, unconstrained datasets imported from CSV files must be audited, queried, and transformed into highly optimized relational structures.

Phase A explores two distinct structural domains—a municipal library system and a football league system—focusing on advanced querying techniques, data migrations, conditional mutations, self-joins, and debugging faulty aggregation logic. Phase B addresses data architecture, walking through a full database engineering lifecycle to transition a fragmented e-commerce spreadsheet marketplace into a normalized, transactional schema following strict database normal forms ($1\text{NF}$, $2\text{NF}$, and $3\text{NF}$).

---

## 🎯 Main Objectives

- **Migrate and Restructure Raw Data:** Transform unconstrained datasets loaded directly from raw CSV files into properly typed tables bound by structural constraints.
- **Implement Robust Structural Constraints:** Enforce data integrity across entities by applying `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, and `UNIQUE` properties.
- **Write Complex Entity Relationships:** Formulate advanced query joins including `INNER JOIN`, `LEFT JOIN` (anti-joins to isolate unlinked records), and `SELF-JOIN` arrangements.
- **Perform Multi-Dimensional Data Aggregations:** Combine, group, and analyze multi-source transactional records using aggregate math functions and logical filtering.
- **Refactor Legacy Code and Debug Groupings:** Audit and optimize broken SQL syntax containing misplaced filter scopes (`WHERE` vs. `HAVING` misalignments).
- **Design Normalized Architectures from Scratch:** Analyze real-world business requirements to map appropriate entity scopes and cardinality limits.
- **Eliminate Systematic Redundancy:** Dissect flat-file data vulnerabilities to systematically resolve $1\text{NF}$, $2\text{NF}$, and $3\text{NF}$ design violations.
- **Execute Immutable Auditing Workflows:** Ensure time-ordered transactional auditing by capturing historical state-of-purchase parameters.

---

## 🛠️ Technologies Used

- **SQL** (Advanced Querying, DDL, and DML)
- **DuckDB** (In-Memory Columnar Database Engine)
- **Deepnote** (Collaborative Cloud-Based Notebook Environment)
- **CSV Dataset Utilities** (`read_csv_auto`)

---

## 🧠 Concepts Practiced

### Relational Modeling & Schema Design

- Entity definition and behavioral isolation.
- Cardinality architecture mapping ($1:1$, $1:N$, and $N:N$ junction frameworks).
- Referential cascading constraints and unique candidate identifiers.

### Advanced Query Design & Computations

- Complex relational algebra using distinct data table aliases.
- Anti-join patterns utilizing `LEFT JOIN` combined with `IS NULL` filters.
- Unifying structural sets to track distinct entity roles concurrently.
- Self-referencing tables via mathematical matrix combination filters.

### Database Maintenance & Data Mutations

- In-place relational structural evolution via schema alterations.
- Targeted attribute modification utilizing explicit logical evaluation scopes.
- Simultaneous relational insertions matching distributed parent dependencies.

### Normalization Engineering

- **First Normal Form ($1\text{NF}$):** Eradicating multi-valued fields and nested array strings.
- **Second Normal Form ($2\text{NF}$):** Resolving partial functional dependencies on composite candidate keys.
- **Third Normal Form ($3\text{NF}$):** Breaking down transitive dependencies tied to non-prime operational attributes.

---

## 🗂️ Business Scenarios

The codebase is engineered across three independent operational simulation environments:

### 🏢 System 1: Municipal Library System

Focused on structural data migration and tracking short-term lending workflows:

- Enforcing programmatic constraints onto loosely typed catalog schemas.
- Isolating uncirculated literature components via anti-join queries.
- Evolving active book catalogs to support structural genre categorization.
- Applying conditional, compounding fine-rate multi-line recalculations.

### ⚽ System 2: Football League Administration

Centered around high-performance sports analytics and complex mathematical aggregations:

- Consolidating historical match goal instances cross-referenced with team identities.
- Constructing non-scoring athlete tallies using selective outer groupings.
- Generating relative team rosters using restrictive row combinations.
- Aggregating dual-role performance metrics to calculate complete point and goal differentials.

### 🛍️ System 3: Artisanal E-Commerce Marketplace

A pure data architecture project focused on decomposing a multi-tenant flat spreadsheet into a secure relational layout:

- Deconstructing interleaved customer, seller, product, and purchase entities.
- Securing $1:1$ financial payouts via isolated banking entity connections.
- Preserving historical transaction price states independently from fluid, changing catalog values.
- Building relational bridge tables to cleanly handle many-to-many catalog tags.

---

## 🚀 Learning Outcomes

By completing this comprehensive practical coursework, the following advanced database skills were mastered:

- Fluidly navigating between relational query composition and declarative schema creation.
- Isolating database entities to construct efficient, data-consistent execution pipelines.
- Recognizing and restructuring multi-valued string attributes into true relational associations.
- Isolating and resolving architectural design flaws in legacy database structures.
- Designing databases that withstand production demands by strictly adhering to $1\text{NF}$, $2\text{NF}$, and $3\text{NF}$ standards.
- Writing immutable financial and inventory audit trails that protect transaction histories from future data alterations.

---

## 👨‍💻 Author

Developed by **Luan Marques** as part of the SQL and Relational Modeling academic coursework.
