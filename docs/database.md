# Database Architecture

## 1. Overview

The ERP uses **PostgreSQL** as its relational database and **Knex.js** as the SQL query builder and database access layer used by the Node.js backend.

The database stores structured information required by the application's business domains, including human resources, attendance, payroll, inventory, customers and production.

This document explains the database layer at a conceptual level. It does not publish the production schema, table definitions, internal identifiers, sample business records or database connection details.

## 2. PostgreSQL

PostgreSQL provides persistent relational storage for the ERP.

The relational model is suitable for business data that requires consistency and relationships between records. Examples of information managed by the application include:

- Employee and HR records.
- Attendance and leave information.
- Payroll records and salary-related items.
- Product and material stock information.
- Customer and commercial-document information.
- Production-related records.

These examples describe business domains, not the exact table structure or database ownership boundaries.

## 3. Knex.js

The backend uses **Knex.js** to build and execute SQL queries.

Knex.js provides a programmatic way to interact with PostgreSQL from the Node.js services. It is also used to manage database migrations.

Using a query builder helps keep database access organized within the backend and makes SQL operations easier to maintain.

## 4. Migrations and Schema Evolution

Database migrations are used to manage changes to the database schema over time.

A migration-based workflow helps keep schema changes explicit and repeatable across development and deployment environments.

Typical migration responsibilities include:

- Creating or modifying database structures.
- Defining relationships and constraints where required.
- Adding indexes when appropriate.
- Applying schema changes in a controlled sequence.

The actual migration files and production schema are not included in this public case study.

## 5. Business Domains and Data Relationships

The database supports multiple related business domains.

At a conceptual level, the application connects operational information such as employees, attendance, payroll, inventory, customers and production records.

For example:

- Attendance information contributes to HR and payroll workflows.
- Payroll records are associated with employee information and salary-related data.
- Inventory records support stock monitoring and manufacturing operations.
- Customer and commercial records support customer-facing workflows.
- Production records support manufacturing activities.

These examples describe the relationships between business processes. They should not be interpreted as a complete entity-relationship diagram or as a representation of the exact production schema.

## 6. Data Integrity and Transactions

Relational database constraints and transactional operations are important for maintaining consistency when business operations involve multiple related changes.

Where an operation requires several database changes to succeed or fail together, database transactions can help prevent partially applied updates.

The implementation details of individual transactions, constraints and business rules remain private.

## 7. Database Access and Service Layer

Backend services access PostgreSQL through the application's database layer.

The frontend does not connect directly to PostgreSQL. It communicates with backend APIs, and the backend is responsible for validating requests and performing the corresponding database operations.

This keeps database credentials and direct database access within the backend environment.

## 8. Environment Separation

Database configuration is managed by the backend deployment environment.

Development and production environments should use separate configuration and credentials. Sensitive connection strings, usernames, passwords, hostnames and other infrastructure details are intentionally excluded from this repository.

## 9. Technology Summary

| Responsibility | Technology |
|---|---|
| Relational database | PostgreSQL |
| Backend database access | Knex.js |
| Database migrations | Knex migrations |
| Application runtime | Node.js services |
| Data access boundary | Backend APIs |

---

**Privacy note:** This public case study does not include database dumps, production table definitions, private migrations, credentials, connection strings or company records.
