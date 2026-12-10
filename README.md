# eSupport — Oracle Database & APEX

eSupport is a service-management database project built with **Oracle SQL**, **PL/SQL**, and **Oracle APEX**.

The project models clients, devices, service points, users and roles, service tickets, invoices, invoice details, and technical documentation. An Oracle APEX application provides a web interface for working with the database.

## Features

- Client management
- Device management
- Service ticket tracking
- Service catalog
- Invoice management
- Service-point and role-based data model
- Warranty and repeat-defect logic
- PL/SQL functions and procedures
- Database views for reporting
- Oracle APEX web interface
- Dashboard overview with live database counts

## Project Structure

```text
e-support-oracle/
├── sql/
│   ├── 01_tables.sql
│   ├── 02_sequences.sql
│   ├── 03_functions.sql
│   ├── 04_procedures.sql
│   ├── 05_views.sql
│   └── 06_insert_data.sql
├── apex/
│   └── f13584.sql
├── README.md
└── .gitignore
```

## Database Setup

Run the SQL scripts in this exact order:

1. `sql/01_tables.sql`
2. `sql/02_sequences.sql`
3. `sql/03_functions.sql`
4. `sql/04_procedures.sql`
5. `sql/05_views.sql`
6. `sql/06_insert_data.sql`

The final script loads sample data used to demonstrate the application.

Run the scripts in a dedicated, empty Oracle schema using a client that supports SQL scripts (for example, SQL Developer's Run Script mode or SQLcl). The PL/SQL files use `/` to execute completed blocks. The table and sequence creation scripts are not intended to be rerun against an already initialized schema.

### Verify the installation

Run these read-only checks in the same schema after executing the six scripts:

```sql
SELECT object_name, object_type, status
FROM user_objects
WHERE object_type IN ('TABLE', 'SEQUENCE', 'FUNCTION', 'PROCEDURE', 'VIEW')
ORDER BY object_type, object_name;

SELECT name, type, line, position, text
FROM user_errors
WHERE attribute = 'ERROR'
ORDER BY name, sequence;
```

Confirm that the expected database objects exist and that the functions, procedures and views are valid. The second query should return no compilation errors.

To check that the demonstration data was loaded:

```sql
SELECT 'KLIENTI' AS table_name, COUNT(*) AS row_count FROM klienti
UNION ALL
SELECT 'PAJISJE', COUNT(*) FROM pajisje
UNION ALL
SELECT 'TICKET', COUNT(*) FROM ticket
UNION ALL
SELECT 'FATURA', COUNT(*) FROM fatura;
```

Each of these tables should contain sample rows after a successful data import. These checks verify basic installation, not the correctness of all business rules.

## Oracle APEX

The exported APEX application is stored in:

```text
apex/f13584.sql
```

Import this file from Oracle APEX using the application import workflow after the database schema objects are available.

The export header identifies the application as eSupport (application ID 13584), exported from Oracle APEX 26.1.2. Check that your target APEX environment supports the export version, and select the workspace and parsing schema containing the database objects during import.

## Main Database Objects

### Tables

- `KLIENTI`
- `ROL`
- `PIKA_SHERBIMI`
- `LLOJ_PAJISJE`
- `MARKA`
- `LLOJ_SHERBIMI`
- `PERDORUES`
- `PAJISJE`
- `PIKA_SHP_SHERBIM`
- `TICKET`
- `FATURA`
- `FATURA_DETAJE`
- `DOKUMENTIM`

### PL/SQL

The project contains functions and procedures for operations such as warranty checks, repeat-defect checks, invoice calculations, client registration, ticket creation, service processing, and documentation management.

### Views

Views are included for presenting ticket information for different application use cases and roles.

## Technologies

- Oracle Database
- SQL
- PL/SQL
- Oracle APEX

## Purpose

This project was developed as a database coursework project and demonstrates relational database design, constraints, sequences, PL/SQL programming, reporting views, sample data, and a web application built on top of the Oracle schema.
