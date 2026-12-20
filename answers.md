# Q01 — Database Foundations

## Question

Explain DBMS, RDBMS, PostgreSQL and SQL using the organization expense scenario. Identify server, database, schema, table, row and column. State how persistent tables differ from a JSON file.

**Submit:** A concise concept map with one scenario example per term.

## Answer

### 1. Definitions

- **DBMS:** Software used to create, store, retrieve, update and manage data. Example: managing an organization's employee and expense records.
- **RDBMS:** A DBMS that stores data in related tables connected through keys. Example: linking employees to their expenses using `employee_id`.
- **PostgreSQL:** An open-source RDBMS used to store and manage the organization's data.
- **SQL:** Structured Query Language, used to create, retrieve, update and delete data in a relational database.

### 2. Database terms

| Term | Organization expense scenario |
|---|---|
| Server | Running PostgreSQL database service. |
| Database | `org_expenses` |
| Schema | `org` |
| Table | `employees` |
| Row | One employee's record. |
| Column | An employee attribute, such as `employee_id` or `full_name`. |

### 3. Concept map

```text
PostgreSQL Server
└── Database: org_expenses
    └── Schema: org
        ├── departments
        ├── employees
        ├── employee_profiles
        ├── categories
        ├── projects
        ├── employee_projects
        └── expenses
```

### 4. Persistent PostgreSQL tables versus JSON files

| PostgreSQL tables | JSON file |
|---|---|
| Store structured data in database tables. | Store data in a file using JSON format. |
| Support primary keys and foreign keys. | Do not automatically enforce relational constraints. |
| Support SQL queries and joins. | Require application code to search and combine related data. |
| Support database transactions. | Do not provide equivalent database transaction management by default. |
| Enforce data types and constraints. | Validation generally depends on application code. |

Q02 — Three-Schema Architecture and Data Independence
Question
Describe external, conceptual and internal schemas. Map a finance report, the entity model and an index to the appropriate levels. Give one example each of logical and physical data independence; distinguish these levels from a PostgreSQL schema namespace.
Answer
1. External schema (View level)

Describes how individual users or departments view the data they need.

Example: The Finance Department views an expense report containing employee names, departments, categories and expense totals.

2. Conceptual schema (Logical level)

Describes the overall logical structure of the database, including entities, attributes, relationships and constraints.

Example: The organization expense database contains departments, employees, employee profiles, categories, projects, expenses and employee-project assignments.

3. Internal schema (Physical level)

Describes how data is physically stored and accessed by the database system.

Example: PostgreSQL uses indexes on columns such as employee_id to improve expense search performance.
Three-level architecture diagram
EXTERNAL LEVEL
Finance Expense Report
         |
CONCEPTUAL LEVEL
Entities, Relationships
and Constraints
         |
INTERNAL LEVEL
Storage and Indexes


4. Logical data independence

The ability to change the conceptual database structure without requiring changes to external views or applications that do not depend on the changed structure.

Example: Adding an optional phone_number column to the employees table should not affect an existing finance report that does not use that column.

5. Physical data independence

The ability to change physical storage or access methods without changing the conceptual structure or application queries.

Example: Creating an index on expenses(employee_id) can improve employee expense searches without changing the table structure or finance report query.

6. Difference from a PostgreSQL schema namespace

The three-schema architecture describes external, conceptual and internal levels of database abstraction.

A PostgreSQL schema is a namespace inside a database. It organizes database objects such as tables, views, functions and sequences.

For example, org is a PostgreSQL schema inside the org_expenses database. It is not the conceptual level of the three-schema architecture.
Mapping
Example	Level
Finance expense report	External
Organization entity model	Conceptual
Index on expenses(employee_id)	Internal
PostgreSQL org namespace	Database namespace

Q03 — Entity Relationship (ER) Diagram
Question
Draw the ER diagram for the seven initial tables in the data contract. Mark primary/foreign keys, optional relationships, one-to-one profiles, one-to-many expenses, the many-to-many project junction and the manager self relationship. List five business rules.
Answer
1. ER diagram

The seven initial tables are:
1. departments
2. employees
3. employee_profiles
4. categories
5. projects
6. employee_projects
7. expenses
Organization Expense Database ER Diagram
departments
- PK department_id
- name (UNIQUE)

1 : many

employees
- PK employee_id
- employee_code (UNIQUE)
- full_name
- email
- FK department_id
- Optional FK manager_id → employees
- hired_on
- is_active

1 : 0 or 1

employee_profiles
- PK, FK employee_id
- phone
- address


1 : many

expenses
- PK expense_id
- FK employee_id
- FK category_id
- amount
- occurred_on
- description
- status



categories
- PK category_id
- name (UNIQUE)
One category can be used by many expenses.

projects
- PK project_id
- name (UNIQUE)
- FK department_id

Many-to-many through junction table

employee_projects
- Composite PK: employee_id, project_id
- FK employee_id
- FK project_id
- assigned_on

The manager relationship is a self-reference: employees.manager_id references employees.employee_id. The profile relationship is optional from the employee's perspective.
2. Primary keys and foreign keys
Table	Primary key	Foreign keys
departments	department_id	None
employees	employee_id	department_id, manager_id
employee_profiles	employee_id	employee_id
categories	category_id	None
projects	project_id	department_id
employee_projects	employee_id, project_id	employee_id, project_id
expenses	expense_id	employee_id, category_id
3. Five business rules
1. Each employee must belong to one existing department. A department can have multiple employees.
2. An employee can have zero or one profile. Each profile belongs to exactly one employee.
3. An employee can submit multiple expenses, but each expense must belong to one existing employee.
4. An employee can work on multiple projects, and a project can have multiple employees. The composite primary key in employee_projects prevents duplicate assignments.
5. An employee may report to another employee. The manager_id foreign key references employees.employee_id, and it can be NULL for employees without a manager.

## Q04 — Types of Keys

### Question

Use employees and employee_projects to distinguish superkey, candidate, primary, alternate, natural, surrogate, composite and foreign keys. Under the contract, identify every employee candidate key and explain why a nonminimal superkey is not a candidate key.

### Answer

### 1. Employees table

| Column | Data type | Constraint |
|---|---|---|
| `employee_id` | INTEGER | Primary key, identity |
| `employee_code` | VARCHAR(30) | NOT NULL, UNIQUE |
| `full_name` | VARCHAR(150) | NOT NULL |
| `email` | VARCHAR(255) | NOT NULL |
| `department_id` | INTEGER | NOT NULL, Foreign key |
| `manager_id` | INTEGER | Optional, self-referencing foreign key |
| `hired_on` | DATE | NOT NULL |
| `is_active` | BOOLEAN | NOT NULL, DEFAULT TRUE |

### 2. Employee_projects table

| Column | Data type | Constraint |
|---|---|---|
| `employee_id` | INTEGER | NOT NULL, Foreign key |
| `project_id` | INTEGER | NOT NULL, Foreign key |
| `assigned_on` | DATE | NOT NULL |

Its composite primary key is:

```sql
PRIMARY KEY (employee_id, project_id)
```

This prevents the same employee from being assigned to the same project more than once.

### 3. Types of keys using the employees table

| Key type | Actual column(s) | Explanation |
|---|---|---|
| Superkey | `employee_id`; `(employee_id, full_name)` | Uniquely identifies an employee. |
| Candidate key | `employee_id`, `employee_code`, `email` | Each uniquely identifies an employee and is minimal. |
| Primary key | `employee_id` | Selected candidate key used as the main identifier. |
| Alternate key | `employee_code`, `email` | Candidate keys not selected as the primary key. |
| Natural key | `employee_code` | A meaningful business identifier assigned to an employee. |
| Surrogate key | `employee_id` | An artificially generated identity value. |
| Foreign key | `department_id` | References `departments.department_id`. |
| Self-referencing foreign key | `manager_id` | References `employees.employee_id`. |

### 4. Employee candidate keys

The three employee candidate keys are:

- `employee_id`: Primary key.
- `employee_code`: Unique and NOT NULL.
- `email`: NOT NULL and protected by a unique index on `LOWER(email)`, preventing duplicate email addresses regardless of letter case.

Each column uniquely identifies an employee individually and is minimal.

### 5. Composite key in employee_projects

The `employee_projects` table uses:

```sql
PRIMARY KEY (employee_id, project_id)
```

Both columns together form a composite primary key.

Neither column alone identifies a unique employee-project assignment. Together, they prevent duplicate assignments of the same employee to the same project.

### 6. Why a nonminimal superkey is not a candidate key

A superkey uniquely identifies a record, but it may contain unnecessary columns.

For example:

```text
(employee_id, full_name)
```

is a superkey because `employee_id` alone already identifies the employee.

However, it is not a candidate key because `full_name` can be removed without losing uniqueness.

A candidate key must be minimal, meaning no attribute can be removed while retaining the ability to uniquely identify a record.

## Q05 — Attribute Closure and Candidate Keys

### Question

For R(employee_id, email, department_id, department_name), use F = {employee_id → email, department_id; email → employee_id; department_id → department_name}. Compute employee_id+, email+ and department_id+ step by step. Find all candidate keys and justify minimality.

### Answer

**1. Given relation**

R(employee_id, email, department_id, department_name)

The functional dependencies are:

1. employee_id → email, department_id
2. email → employee_id
3. department_id → department_name

**2. Compute employee_id⁺**

Initial closure:

employee_id⁺ = {employee_id}

Apply employee_id → email, department_id:

= {employee_id, email, department_id}

Apply department_id → department_name:

= {employee_id, email, department_id, department_name}

Therefore:

employee_id⁺ = R

**3. Compute email⁺**

Initial closure:

email⁺ = {email}

Apply email → employee_id:

= {email, employee_id}

Apply employee_id → email, department_id:

= {email, employee_id, department_id}

Apply department_id → department_name:

= {email, employee_id, department_id, department_name}

Therefore:

email⁺ = R

**4. Compute department_id⁺**

Initial closure:

department_id⁺ = {department_id}

Apply department_id → department_name:

= {department_id, department_name}

No further attributes can be added.

Therefore:

department_id⁺ = {department_id, department_name}

**5. Find all candidate keys**

A candidate key must determine every attribute in the relation.

| Attribute set | Closure | Candidate key? |
|---|---|---|
| {employee_id} | All four attributes | Yes |
| {email} | All four attributes | Yes |
| {department_id} | department_id, department_name | No |

Therefore, the candidate keys are:

- {employee_id}
- {email}

**6. Justify minimality**

- employee_id is a candidate key because its closure contains all four attributes. It is minimal because it consists of one attribute.
- email is also a candidate key because its closure contains all four attributes. It is minimal because it consists of one attribute.
- department_id is not a candidate key because its closure does not contain employee_id or email.

No additional composite candidate keys exist because employee_id and email individually determine the entire relation.

Q06 — Normalization: 1NF, 2NF, 3NF and BCNF
Question
For ExpenseExport(expense_id, employee_id, employee_name, department_id, department_name, category_id, category_name, amount), assume expense_id determines all fields, employee_id determines employee_name and department_id, department_id determines department_name, and category_id determines category_name.

Explain anomalies and normalize through 1NF, 2NF and 3NF. Check BCNF for the resulting relations under only these dependencies.

Submit: Decomposition, dependencies, lossless-join reasoning and a BCNF explanation. State that atomicity alone does not prove 3NF.
Answer
1. Functional dependencies
Let the original relation be:

ExpenseExport(expense_id, employee_id, employee_name, department_id, department_name, category_id, category_name, amount)

The given functional dependencies are:
1. expense_id → employee_id, employee_name, department_id, department_name, category_id, category_name, amount
2. employee_id → employee_name, department_id
3. department_id → department_name
4. category_id → category_name
Candidate key: expense_id

Because expense_id determines every attribute in the relation, it uniquely identifies each expense record.
2. Anomalies
- Update anomaly: If an employee's department name changes, the department information may need to be updated in several expense records.
- Insertion anomaly: A department, employee or category cannot be recorded independently unless an expense record is also inserted.
- Deletion anomaly: Deleting an employee's last expense record could also remove the only stored occurrence of that employee's department or category information.
3. First Normal Form (1NF)
A relation is in 1NF when every attribute contains a single atomic value rather than repeating groups or multiple values.

Assuming each field in ExpenseExport contains one atomic value, the original relation already satisfies 1NF.

However, atomicity alone does not prove 3NF. Functional dependencies must also be examined.
4. Second Normal Form (2NF)
A relation is in 2NF when it is in 1NF and every non-key attribute is fully dependent on the whole candidate key.

The only candidate key is the single-column key expense_id.

Since a single-column candidate key cannot have a partial dependency, the original relation satisfies 2NF.

However, transitive dependencies remain:
- expense_id → employee_id → employee_name
- expense_id → employee_id → department_id → department_name
- expense_id → category_id → category_name
Therefore, the relation does not satisfy 3NF.
5. Third Normal Form (3NF) decomposition
Decompose the original relation into four relations.

Expenses
Column	Key / constraint
expense_id	Primary key
employee_id	Foreign key
category_id	Foreign key
amount	Expense amount
Employees
Column	Key / constraint
employee_id	Primary key
employee_name	Employee name
department_id	Foreign key
Departments
Column	Key / constraint
department_id	Primary key
department_name	Department name
Categories
Column	Key / constraint
category_id	Primary key
category_name	Category name
The resulting functional dependencies are:
Relation	Functional dependency
Expenses	expense_id → employee_id, category_id, amount
Employees	employee_id → employee_name, department_id
Departments	department_id → department_name
Categories	category_id → category_name
The employee, department and category descriptions are stored once in their respective relations rather than repeated for every expense.
6. Lossless-join reasoning
The decomposition is lossless under the given functional dependencies:
- expense_id identifies each expense.
- employee_id identifies each employee.
- department_id identifies each department.
- category_id identifies each category.
The relations can be joined using their primary-key and foreign-key relationships:
- Expenses joins Employees using employee_id.
- Employees joins Departments using department_id.
- Expenses joins Categories using category_id.
Because each referenced key uniquely identifies its corresponding record, joining the decomposed relations reconstructs the original expense information without introducing spurious combinations, assuming the stated dependencies hold.

The decomposition also preserves the given functional dependencies because each dependency is represented within one of the resulting relations.
7. BCNF check
A relation satisfies BCNF when every non-trivial functional dependency has a determinant that is a candidate key.
Relation	Determinant	Candidate key	BCNF
Expenses	expense_id	expense_id	Yes
Employees	employee_id	employee_id	Yes
Departments	department_id	department_id	Yes
Categories	category_id	category_id	Yes
Under only the functional dependencies provided in the question, every determinant in the decomposed relations is a candidate key.

Therefore, all four resulting relations satisfy BCNF.

# Q07 — PostgreSQL Environment and Database Creation

## Question

Install or use the mentor-provided PostgreSQL environment. Record `SELECT version()`, connect using `psql` or pgAdmin, and create a dedicated `org_expenses` database and `org` schema. Explain why `CREATE DATABASE` runs separately from a transaction block.

**Submit:** Version output, connection steps and `00_database.sql` plus `01_schema.sql`.

## Answer

### 1. PostgreSQL Environment

The project uses PostgreSQL 18.7 on Windows.

**Version verification:**

Executed:

```sql
SELECT version();
```

Output:

```text
PostgreSQL 18.7 on x86_64-windows, compiled by msvc-19.44.35230, 64-bit
```

### 2. Database Creation

The dedicated project database is named `org_expenses`.

The database creation command is:

```sql
CREATE DATABASE org_expenses;
```

### 3. Connection Using pgAdmin 4

The following steps were used:

1. Opened pgAdmin 4.
2. Expanded the registered PostgreSQL server.
3. Located the `org_expenses` database.
4. Connected to the database.
5. Opened Query Tool to execute SQL statements.

### 4. Schema Creation

The project uses a schema named `org` inside the `org_expenses` database.

The schema creation statement is:

```sql
CREATE SCHEMA IF NOT EXISTS org;
```

The project tables are organized under this schema.

### 5. Why CREATE DATABASE Runs Separately

PostgreSQL does not allow `CREATE DATABASE` inside a transaction block.

Therefore, the database must be created as a separate command before connecting to it and executing the schema creation script.

The schema and its tables are created after connecting to `org_expenses`.

### 6. Deliverables

- `00_database.sql`: Creates the dedicated `org_expenses` database.
- `01_schema.sql`: Creates the project schema and its tables.
- PostgreSQL version output: Confirms the installed PostgreSQL environment.
- pgAdmin 4: Used to connect to and manage the project database.

**Result:** The PostgreSQL environment, dedicated database and project schema were successfully established.

# Q08 — Creating Departments, Categories and Projects

## Question

Create `departments`, `categories` and `projects` in dependency order. Choose identity keys and suitable PostgreSQL types; add required names, uniqueness and project department FK. Explain one reason to choose `DATE`, `TIMESTAMPTZ` and `NUMERIC` in this system.

**Submit:** Runnable DDL and three type justifications.

## Answer

### 1. Table Creation DDL

**Departments**

```sql
CREATE TABLE org.departments (
    department_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);
```

**Categories**

```sql
CREATE TABLE org.categories (
    category_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);
```

**Projects**

```sql
CREATE TABLE org.projects (
    project_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE,
    department_id INTEGER NOT NULL,
    CONSTRAINT fk_projects_department
        FOREIGN KEY (department_id)
        REFERENCES org.departments(department_id)
        ON DELETE RESTRICT
);
```

### 2. Creation Order

The tables are created in this order:

1. `departments`
2. `categories`
3. `projects`

Departments must exist before projects because `projects.department_id` references `departments.department_id`.

Categories have no dependency on these two tables.

### 3. Data Type Justifications

- **DATE:** Stores calendar dates, such as employee hiring dates or expense occurrence dates, without storing a time of day.
- **TIMESTAMPTZ:** Stores timestamps with time-zone awareness, useful for recording when an expense record was updated.
- **NUMERIC:** Stores financial amounts accurately using decimal precision, avoiding floating-point rounding errors.

### 4. Constraints

- Identity columns generate primary key values.
- `NOT NULL` ensures required names are provided.
- `UNIQUE` prevents duplicate department, category and project names.
- The project department foreign key ensures that every project references an existing department.
- `ON DELETE RESTRICT` prevents deletion of a department while projects still reference it.

**Result:** The three tables are created with identity primary keys, required names, uniqueness constraints and the project-to-department foreign key.

# Q09 — Creating Employees and Employee Profiles

## Question

Create `employees` and `employee_profiles`. Implement required and optional FKs, alternate keys and one-to-one profile design. Prevent direct self-management with a row CHECK. Explain why that CHECK does not prevent longer manager cycles.

**Submit:** DDL, valid parent/child inserts and one rejected self-manager case.

## Answer

### 1. Employees Table

```sql
CREATE TABLE org.employees (
    employee_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    employee_code VARCHAR(30) NOT NULL UNIQUE,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    department_id INTEGER NOT NULL,
    manager_id INTEGER,
    hired_on DATE NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT fk_employees_department
        FOREIGN KEY (department_id)
        REFERENCES org.departments(department_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_employees_manager
        FOREIGN KEY (manager_id)
        REFERENCES org.employees(employee_id)
        ON DELETE SET NULL,

    CONSTRAINT chk_employee_not_own_manager
        CHECK (manager_id IS NULL OR manager_id <> employee_id)
);
```

### 2. Email Alternate Key

Email must be unique regardless of letter case. The following unique index enforces that requirement:

```sql
CREATE UNIQUE INDEX uq_employees_email_lower
ON org.employees (LOWER(email));
```

The employee alternate keys are:

- `employee_code`: Unique and NOT NULL.
- `email`: NOT NULL and unique through the case-insensitive index.

The primary key is `employee_id`.

### 3. Employee Profiles Table

```sql
CREATE TABLE org.employee_profiles (
    employee_id INTEGER PRIMARY KEY,
    phone VARCHAR(20),
    address TEXT,

    CONSTRAINT fk_employee_profiles_employee
        FOREIGN KEY (employee_id)
        REFERENCES org.employees(employee_id)
        ON DELETE CASCADE
);
```

The `employee_id` column is both the primary key and foreign key.

This creates a one-to-one relationship:

- An employee can have zero or one profile.
- Every profile must belong to exactly one employee.
- Multiple profiles cannot be created for the same employee because `employee_id` is the primary key.

### 4. Valid Parent and Child Inserts

First, insert a manager:

```sql
INSERT INTO org.employees (
    employee_code,
    full_name,
    email,
    department_id,
    hired_on
)
VALUES (
    'EMP100',
    'Arun Kumar',
    'arun@example.com',
    (SELECT department_id
     FROM org.departments
     WHERE name = 'IT'),
    '2025-01-10'
);
```

Next, insert an employee who reports to that manager:

```sql
INSERT INTO org.employees (
    employee_code,
    full_name,
    email,
    department_id,
    manager_id,
    hired_on
)
VALUES (
    'EMP101',
    'Meera Nair',
    'meera@example.com',
    (SELECT department_id
     FROM org.departments
     WHERE name = 'IT'),
    (SELECT employee_id
     FROM org.employees
     WHERE employee_code = 'EMP100'),
    '2025-02-15'
);
```

Both inserts use existing department and manager records.

### 5. Employee Profile Insert

```sql
INSERT INTO org.employee_profiles (
    employee_id,
    phone,
    address
)
VALUES (
    (SELECT employee_id
     FROM org.employees
     WHERE employee_code = 'EMP101'),
    '9876543210',
    'Thiruvananthapuram, Kerala'
);
```

### 6. Rejected Self-Management Case

The following insert attempts to make an employee their own manager:

```sql
INSERT INTO org.employees (
    employee_id,
    employee_code,
    full_name,
    email,
    department_id,
    manager_id,
    hired_on
)
VALUES (
    999,
    'EMP999',
    'Test Employee',
    'test999@example.com',
    (SELECT department_id
     FROM org.departments
     WHERE name = 'IT'),
    999,
    '2025-03-01'
);
```

**Expected result:** PostgreSQL rejects the insert because it violates `chk_employee_not_own_manager`.

The transaction must be rolled back after this expected failure if the statement was executed inside an explicit transaction.

### 7. Why the CHECK Does Not Prevent Longer Manager Cycles

The CHECK constraint only compares an employee's `manager_id` with that employee's own `employee_id`.

It prevents direct self-management, such as:

`Employee A → Employee A`

However, it cannot prevent longer cycles, such as:

`Employee A → Employee B → Employee C → Employee A`

Each individual row can satisfy the CHECK constraint even though the overall management hierarchy contains a cycle.

Preventing longer cycles requires additional validation, such as a recursive query or trigger that checks the existing management hierarchy.

**Result:** The employee and profile tables support required and optional foreign keys, alternate keys, one-to-one profiles and prevention of direct self-management.

# Q10 — Creating Expenses and Employee Projects

## Question

Create `expenses` and `employee_projects` using contract. Implement positive required amount, valid status, required dates and composite junction key. Choose and explain delete actions for each FK; retain employees referenced by expenses.

**Submit:** DDL and documented referential actions.

## Answer

### 1. Expenses Table

```sql
CREATE TABLE org.expenses (
    expense_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    employee_id INTEGER NOT NULL,
    category_id INTEGER NOT NULL,
    amount NUMERIC(12,2) NOT NULL,
    occurred_on DATE NOT NULL,
    description TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'draft',
    receipt_reference TEXT,
    updated_at TIMESTAMPTZ,

    CONSTRAINT fk_expenses_employee
        FOREIGN KEY (employee_id)
        REFERENCES org.employees(employee_id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_expenses_category
        FOREIGN KEY (category_id)
        REFERENCES org.categories(category_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_expenses_positive_amount
        CHECK (amount > 0),

    CONSTRAINT chk_expenses_valid_status
        CHECK (
            status IN ('draft', 'submitted', 'approved', 'rejected')
        )
);
```

### 2. Employee Projects Junction Table

```sql
CREATE TABLE org.employee_projects (
    employee_id INTEGER NOT NULL,
    project_id INTEGER NOT NULL,
    assigned_on DATE NOT NULL,

    CONSTRAINT pk_employee_projects
        PRIMARY KEY (employee_id, project_id),

    CONSTRAINT fk_employee_projects_employee
        FOREIGN KEY (employee_id)
        REFERENCES org.employees(employee_id)
        ON DELETE CASCADE,

    CONSTRAINT fk_employee_projects_project
        FOREIGN KEY (project_id)
        REFERENCES org.projects(project_id)
        ON DELETE CASCADE
);
```

The composite primary key `(employee_id, project_id)` prevents the same employee from being assigned to the same project more than once.

### 3. Referential Actions and Justifications

| Foreign key | Delete action | Reason |
|---|---|---|
| `expenses.employee_id` | RESTRICT | Prevents deleting an employee who has expense records. |
| `expenses.category_id` | RESTRICT | Prevents deleting a category referenced by expenses. |
| `employee_projects.employee_id` | CASCADE | Removes project assignments when an employee is deleted. |
| `employee_projects.project_id` | CASCADE | Removes employee assignments when a project is deleted. |

The employee foreign key in `expenses` uses `ON DELETE RESTRICT` to retain employees referenced by expense records.

The junction table uses `ON DELETE CASCADE` because its assignment records depend on the existence of both the employee and the project.

### 4. Required Constraints

- `amount` uses `NUMERIC(12,2)` for accurate financial values.
- `amount` is `NOT NULL` and must be greater than zero.
- `occurred_on` uses `DATE` and is required.
- `status` is required and defaults to `draft`.
- The status CHECK permits only `draft`, `submitted`, `approved` and `rejected`.
- The junction table uses a composite primary key to prevent duplicate assignments.

**Result:** The expenses and employee_projects tables support the required financial validations, status restrictions, dates, relationships and referential actions.

# Q11 — Creating Deterministic Synthetic Seed Data

## Question

Create deterministic synthetic seed SQL meeting every minimum and edge case. Parents before children/managers before reports. Baseline row counts and totals; no hard-coded assumptions identity values contiguous.

**Submit:** Deterministic seed SQL and baseline verification query.

## Answer

### 1. Synthetic Dataset

The project uses deterministic synthetic data with fixed identity values and predefined records.

| Table | Records |
|---|---:|
| departments | 6 |
| employees | 12 |
| employee_profiles | 6 |
| categories | 8 |
| projects | 5 |
| employee_projects | 12 |
| expenses | 42 |

### 2. Insertion Order

The records are inserted in dependency order:

1. Departments
2. Employees
3. Employee profiles
4. Categories
5. Projects
6. Employee-project assignments
7. Expenses

Parent records are inserted before dependent records.

Managers are also inserted before employees who report to them. For example:

- Employee 101 has no manager.
- Employee 102 reports to employee 101.
- Employee 105 reports to employee 102.
- Employee 109 reports to employee 108.
- Employee 112 reports to employee 107.

This ensures that referenced employees already exist when manager relationships are created.

### 3. Edge Cases Included

| Edge case | Implementation |
|---|---|
| Department without employees | Research department |
| Employee without manager | Employees 101 and 110 |
| Employee without profile | Six employees have no profile |
| Category without expenses | Other |
| Category with rejected expenses only | Compliance |
| Expense with NULL description | Employee 109's July expense |
| Multiple expense statuses | draft, submitted, approved, rejected |
| Multiple employees assigned to projects | Employee-project junction records |

These cases support testing of joins, aggregation, NULL handling, category summaries and status-based reports.

### 4. Identity Sequence Management

Explicit identity values are used for deterministic seed records.

After insertion, the identity sequences are reset using `setval()` and `pg_get_serial_sequence()`.

Example:

```sql
SELECT setval(
    pg_get_serial_sequence('org.employees', 'employee_id'),
    (SELECT MAX(employee_id) FROM org.employees)
);
```

The same approach is applied to departments, categories and projects.

This allows subsequent automatically generated IDs to continue after the highest seeded ID without assuming that identity values are always contiguous.

### 5. Baseline Row Counts

The following query verifies the number of records in each table:

```sql
SELECT 'departments' AS table_name, COUNT(*) AS row_count
FROM org.departments

UNION ALL

SELECT 'employees', COUNT(*)
FROM org.employees

UNION ALL

SELECT 'employee_profiles', COUNT(*)
FROM org.employee_profiles

UNION ALL

SELECT 'categories', COUNT(*)
FROM org.categories

UNION ALL

SELECT 'projects', COUNT(*)
FROM org.projects

UNION ALL

SELECT 'employee_projects', COUNT(*)
FROM org.employee_projects

UNION ALL

SELECT 'expenses', COUNT(*)
FROM org.expenses;
```

Expected baseline counts:

| Table | Expected rows |
|---|---:|
| departments | 6 |
| employees | 12 |
| employee_profiles | 6 |
| categories | 8 |
| projects | 5 |
| employee_projects | 12 |
| expenses | 42 |

### 6. Total Expense Verification

```sql
SELECT
    COUNT(*) AS total_expenses,
    SUM(amount) AS total_expense_amount
FROM org.expenses;
```

Expected result:

| Total expenses | Total expense amount |
|---:|---:|
| 42 | 286000.00 |

### 7. Category Spending Verification

The following query uses a LEFT JOIN so that categories without expenses are also displayed.

```sql
SELECT
    c.name AS category,
    COUNT(ex.expense_id) AS expense_count,
    COALESCE(SUM(ex.amount), 0) AS total_spending
FROM org.categories c
LEFT JOIN org.expenses ex
    ON c.category_id = ex.category_id
GROUP BY c.category_id, c.name
ORDER BY c.category_id;
```

Expected results:

| Category | Expenses | Total spending |
|---|---:|---:|
| Travel | 8 | 65,800.00 |
| Food | 8 | 13,000.00 |
| Accommodation | 8 | 41,500.00 |
| Equipment | 5 | 107,200.00 |
| Software | 7 | 20,500.00 |
| Training | 5 | 35,500.00 |
| Other | 0 | 0.00 |
| Compliance | 1 | 2,500.00 |
| **Total** | **42** | **286,000.00** |

### 8. Monthly Spending Tie Verification

The following query compares July spending for employees 101 and 104:

```sql
SELECT
    e.full_name AS employee,
    SUM(ex.amount) AS july_spending
FROM org.employees e
JOIN org.expenses ex
    ON e.employee_id = ex.employee_id
WHERE ex.occurred_on >= DATE '2026-07-01'
  AND ex.occurred_on < DATE '2026-08-01'
  AND e.employee_id IN (101, 104)
GROUP BY e.employee_id, e.full_name
ORDER BY e.employee_id;
```

Expected results:

| Employee | July spending |
|---|---:|
| Rahul Sharma | 23,000.00 |
| Sneha Singh | 1,800.00 |

## Result

The synthetic dataset contains seven initial tables with deterministic records, respects foreign key dependencies and manager insertion order, includes important edge cases, resets identity sequences and provides baseline verification queries for row counts, expense totals and category spending.

# Q12 — Constraint Validation and Error Recovery

## Question

Test the database constraints by attempting to insert a duplicate employee email, a missing employee name, a nonpositive expense amount, an invalid expense status, a missing parent reference and a duplicate employee-project assignment.

Explain why `CHECK (amount > 0)` alone allows NULL. Use isolated transactions or savepoints so that expected failures do not prevent subsequent tests.

**Submit:** One valid control case and six rejected cases with recovery.

## Answer

### 1. Constraint Validation

The database validation tests cover six rejected cases and one valid control case.

| Test | Expected result | Constraint involved |
|---|---|---|
| Duplicate employee email | Rejected | Unique index on `LOWER(email)` |
| Missing employee name | Rejected | `NOT NULL` |
| Nonpositive expense amount | Rejected | `CHECK (amount > 0)` |
| Invalid expense status | Rejected | Status CHECK constraint |
| Missing employee reference | Rejected | Foreign key |
| Duplicate employee-project assignment | Rejected | Composite primary key |

### 2. Valid Control Case

A valid expense is submitted using the database function:

```sql
BEGIN;

SELECT org.submit_expense(
    101,
    1,
    750,
    CURRENT_DATE,
    'Validation control test'
);

SELECT expense_id, employee_id, amount, status
FROM org.expenses
ORDER BY expense_id DESC
LIMIT 1;

ROLLBACK;
```

The valid expense submission should succeed.

The transaction is rolled back after verification so that the control test does not permanently change the baseline data.

### 3. Test 1 — Duplicate Employee Email

The database uses a unique index on `LOWER(email)` to prevent duplicate email addresses regardless of letter case.

```sql
DO $$
DECLARE
    v_employee_id INTEGER;
    v_duplicate_email VARCHAR(255);
    v_rejected BOOLEAN := FALSE;
BEGIN
    SELECT employee_id
    INTO v_employee_id
    FROM org.employees
    ORDER BY employee_id
    LIMIT 1;

    SELECT email
    INTO v_duplicate_email
    FROM org.employees
    WHERE employee_id <> v_employee_id
    ORDER BY employee_id
    LIMIT 1;

    BEGIN
        UPDATE org.employees
        SET email = UPPER(v_duplicate_email)
        WHERE employee_id = v_employee_id;
    EXCEPTION
        WHEN unique_violation THEN
            v_rejected := TRUE;
    END;

    IF NOT v_rejected THEN
        RAISE EXCEPTION 'TEST FAILED: Duplicate email was accepted';
    END IF;

    RAISE NOTICE 'PASS: Duplicate email was rejected';
END;
$$;
```

**Expected result:** The duplicate email is rejected by the unique index.

### 4. Test 2 — Missing Employee Name

```sql
DO $$
DECLARE
    v_rejected BOOLEAN := FALSE;
BEGIN
    BEGIN
        INSERT INTO org.employees (
            employee_code,
            full_name,
            email,
            department_id,
            hired_on
        )
        VALUES (
            'EMPTEST',
            NULL,
            'test_missing_name@example.com',
            (
                SELECT department_id
                FROM org.departments
                WHERE name = 'IT'
            ),
            CURRENT_DATE
        );
    EXCEPTION
        WHEN not_null_violation THEN
            v_rejected := TRUE;
    END;

    IF NOT v_rejected THEN
        RAISE EXCEPTION 'TEST FAILED: Missing employee name was accepted';
    END IF;

    RAISE NOTICE 'PASS: Missing employee name was rejected';
END;
$$;
```

**Expected result:** PostgreSQL rejects the insert because `full_name` is NOT NULL.

### 5. Test 3 — Nonpositive Expense Amount

```sql
DO $$
DECLARE
    v_rejected BOOLEAN := FALSE;
BEGIN
    BEGIN
        PERFORM org.submit_expense(
            101,
            1,
            -500,
            CURRENT_DATE,
            'Negative amount test'
        );
    EXCEPTION
        WHEN SQLSTATE 'P0001' THEN
            v_rejected := TRUE;
    END;

    IF NOT v_rejected THEN
        RAISE EXCEPTION 'TEST FAILED: Negative amount was accepted';
    END IF;

    RAISE NOTICE 'PASS: Negative amount was rejected';
END;
$$;
```

**Expected result:** The negative amount is rejected by the expense submission validation.

### 6. Test 4 — Invalid Expense Status

```sql
DO $$
DECLARE
    v_rejected BOOLEAN := FALSE;
BEGIN
    BEGIN
        INSERT INTO org.expenses (
            employee_id,
            category_id,
            amount,
            occurred_on,
            description,
            status
        )
        VALUES (
            101,
            1,
            500,
            CURRENT_DATE,
            'Invalid status test',
            'invalid_status'
        );
    EXCEPTION
        WHEN check_violation THEN
            v_rejected := TRUE;
    END;

    IF NOT v_rejected THEN
        RAISE EXCEPTION 'TEST FAILED: Invalid status was accepted';
    END IF;

    RAISE NOTICE 'PASS: Invalid status was rejected';
END;
$$;
```

**Expected result:** The invalid status is rejected by the status CHECK constraint.

### 7. Test 5 — Missing Parent Reference

```sql
DO $$
DECLARE
    v_rejected BOOLEAN := FALSE;
BEGIN
    BEGIN
        INSERT INTO org.expenses (
            employee_id,
            category_id,
            amount,
            occurred_on,
            description,
            status
        )
        VALUES (
            999999,
            1,
            500,
            CURRENT_DATE,
            'Missing employee test',
            'submitted'
        );
    EXCEPTION
        WHEN foreign_key_violation THEN
            v_rejected := TRUE;
    END;

    IF NOT v_rejected THEN
        RAISE EXCEPTION 'TEST FAILED: Missing employee reference was accepted';
    END IF;

    RAISE NOTICE 'PASS: Missing employee reference was rejected';
END;
$$;
```

**Expected result:** The insert is rejected because employee `999999` does not exist.

### 8. Test 6 — Duplicate Employee-Project Assignment

```sql
DO $$
DECLARE
    v_employee_id INTEGER;
    v_project_id INTEGER;
    v_rejected BOOLEAN := FALSE;
BEGIN
    SELECT employee_id, project_id
    INTO v_employee_id, v_project_id
    FROM org.employee_projects
    LIMIT 1;

    BEGIN
        INSERT INTO org.employee_projects (
            employee_id,
            project_id,
            assigned_on
        )
        VALUES (
            v_employee_id,
            v_project_id,
            CURRENT_DATE
        );
    EXCEPTION
        WHEN unique_violation THEN
            v_rejected := TRUE;
    END;

    IF NOT v_rejected THEN
        RAISE EXCEPTION 'TEST FAILED: Duplicate assignment was accepted';
    END IF;

    RAISE NOTICE 'PASS: Duplicate project assignment was rejected';
END;
$$;
```

**Expected result:** The composite primary key `(employee_id, project_id)` rejects the duplicate assignment.

### 9. Why CHECK Alone Allows NULL

Consider:

```sql
amount NUMERIC(12,2) CHECK (amount > 0)
```

If `amount` is NULL, the expression `amount > 0` evaluates to UNKNOWN rather than FALSE.

PostgreSQL CHECK constraints reject FALSE but accept TRUE or UNKNOWN.

Therefore, a CHECK constraint alone does not prevent NULL values.

The correct definition is:

```sql
amount NUMERIC(12,2) NOT NULL CHECK (amount > 0)
```

This enforces both requirements:

- The amount must be provided.
- The amount must be greater than zero.

### 10. Transaction Recovery

The validation tests use nested PL/pgSQL exception blocks.

For example:

```sql
BEGIN
    INSERT INTO org.expenses (...);
EXCEPTION
    WHEN check_violation THEN
        RAISE NOTICE 'Expected validation failure';
END;
```

The inner exception block acts as a subtransaction.

When the expected error occurs, PostgreSQL rolls back the changes made within that inner block. The outer block can continue executing subsequent tests.

Explicit transactions are also used for successful tests that need to be rolled back after verification.

### 11. Expected Validation Results

| Case | Expected outcome |
|---|---|
| Valid expense submission | PASS |
| Duplicate email | Rejected |
| Missing employee name | Rejected |
| Negative expense amount | Rejected |
| Invalid expense status | Rejected |
| Missing employee reference | Rejected |
| Duplicate project assignment | Rejected |

## Result

The validation tests demonstrate that the database enforces uniqueness, required values, positive financial amounts, valid expense statuses, foreign key relationships and composite primary keys.

Nested exception blocks and transaction rollback allow expected failures to be tested without preventing subsequent validation cases.

## Question 13 — Filtering, Projection, Ordering and Limiting

**Question**

List employee code, name and email for active employees hired before 2026-07-01. Sort by name then employee_id; return the first five. Explain WHERE, projection, ORDER BY and LIMIT.

**Submit:** Query and output showing deterministic ordering.

### SQL Query

```sql
SELECT
    employee_code,
    full_name,
    email
FROM org.employees
WHERE is_active IS TRUE
  AND hired_on < DATE '2026-07-01'
ORDER BY
    full_name ASC,
    employee_id ASC
LIMIT 5;
```

### Actual Database Output

Executed in pgAdmin 4 using the `org_expenses` database.

| employee_code | full_name | email |
|---|---|---|
| EMP103 | Amit Kumar | amit@company.com |
| EMP108 | Ananya Roy | ananya@company.com |
| EMP105 | Arjun Das | arjun@company.com |
| EMP112 | Isha Patel | isha@company.com |
| EMP109 | Karan Mehta | karan@company.com |

**Rows returned:** 5

### Explanation

1. **WHERE:** Filters employees who are active and whose hiring date is before 2026-07-01.
2. **Projection:** Selects only `employee_code`, `full_name` and `email` for display.
3. **ORDER BY:** Sorts names alphabetically in ascending order. `employee_id` provides a secondary ordering rule if two employees have the same name, ensuring deterministic ordering.
4. **LIMIT:** Restricts the result to the first five rows.

# Q14 — NULL and Search Conditions

## Question

14 NULL and search conditions

Find employees without managers, descriptions containing taxi regardless of case, and expenses in the half-open interval 2026-07-01 through 2026-10-01 with amounts between 100 and 1000 inclusive. Show why = NULL fails to find missing values.

**Submit:** Three queries plus an explanation of NULL semantics.

## Answer

### 1. Find employees without managers

**SQL query**

```sql
SELECT
    employee_id,
    employee_code,
    full_name,
    manager_id
FROM org.employees
WHERE manager_id IS NULL
ORDER BY employee_id;
```

**Actual output**

| employee_id | employee_code | full_name | manager_id |
|---:|---|---|---|
| 101 | EMP101 | Rahul Sharma | NULL |
| 110 | EMP110 | Meera Nair | NULL |

**Rows returned:** 2

### 2. Find descriptions containing taxi regardless of case

**SQL query**

```sql
SELECT
    expense_id,
    employee_id,
    description
FROM org.expenses
WHERE description ILIKE '%taxi%'
ORDER BY expense_id;
```

**Actual output**

| expense_id | employee_id | description |
|---:|---:|---|
| 7 | 102 | Taxi expenses |

**Rows returned:** 1

PostgreSQL's `ILIKE` performs case-insensitive pattern matching. The `%` wildcards allow characters before or after the word `taxi`.

### 3. Find expenses within the specified date and amount ranges

**SQL query**

```sql
SELECT
    expense_id,
    employee_id,
    amount,
    occurred_on,
    description
FROM org.expenses
WHERE occurred_on >= DATE '2026-07-01'
  AND occurred_on < DATE '2026-10-01'
  AND amount BETWEEN 100 AND 1000
ORDER BY occurred_on, expense_id;
```

**Actual output**

No rows returned.

**Rows returned:** 0

To verify the date interval independently, this query was executed without the amount restriction:

```sql
SELECT
    expense_id,
    employee_id,
    amount,
    occurred_on,
    description
FROM org.expenses
WHERE occurred_on >= DATE '2026-07-01'
  AND occurred_on < DATE '2026-10-01'
ORDER BY amount, expense_id;
```

The actual output contained 42 expenses, with amounts ranging from 1,200.00 to 30,000.00. Therefore, none satisfied the required amount range of 100 to 1,000 inclusive.

The zero-row result is correct, and the existing data was not changed.

The date interval is half-open: `>= DATE '2026-07-01'` includes the starting date, while `< DATE '2026-10-01'` excludes the ending date. `BETWEEN 100 AND 1000` includes both amount endpoints.

### 4. Why `= NULL` fails

**Incorrect query**

```sql
SELECT
    employee_id,
    employee_code,
    full_name,
    manager_id
FROM org.employees
WHERE manager_id = NULL;
```

**Actual result:** No rows returned.

**Correct query**

```sql
SELECT
    employee_id,
    employee_code,
    full_name,
    manager_id
FROM org.employees
WHERE manager_id IS NULL
ORDER BY employee_id;
```

**Actual output**

| employee_id | employee_code | full_name | manager_id |
|---:|---|---|---|
| 101 | EMP101 | Rahul Sharma | NULL |
| 110 | EMP110 | Meera Nair | NULL |

**Rows returned:** 2

### Explanation of NULL semantics

SQL uses three-valued logic: TRUE, FALSE and UNKNOWN.

- `manager_id = NULL` evaluates to UNKNOWN because NULL represents a missing or unknown value.
- A `WHERE` clause returns only rows for which its condition evaluates to TRUE. Therefore, `manager_id = NULL` returns no matching rows.
- `manager_id IS NULL` correctly checks whether the column contains a NULL value.
- `manager_id IS NOT NULL` identifies rows where a value is present.

# Q15 — Create and Return Data

## Question

15 Create and return data

Insert a new valid expense and return its generated ID, amount and status using RETURNING. Read it back using the returned ID. Explain how this demonstrates Create and Read in CRUD.

**Submit:** INSERT RETURNING, follow-up SELECT and output.

## Answer

### 1. Insert a new expense using RETURNING

**SQL query**

```sql
INSERT INTO org.expenses (
    employee_id,
    category_id,
    amount,
    occurred_on,
    description,
    status
)
SELECT
    101,
    category_id,
    850.00,
    DATE '2026-10-01',
    'Q15 disposable CRUD test',
    'draft'
FROM org.categories
WHERE name = 'Travel'
RETURNING expense_id, amount, status;
```

**Actual output**

| expense_id | amount | status |
|---:|---:|---|
| 46 | 850.00 | draft |

The database automatically generated `expense_id = 46`. The `RETURNING` clause immediately displayed the generated ID, amount and status.

### 2. Read the inserted expense using its returned ID

**SQL query**

```sql
SELECT
    expense_id,
    employee_id,
    category_id,
    amount,
    occurred_on,
    description,
    status
FROM org.expenses
WHERE expense_id = 46;
```

**Actual output**

| expense_id | employee_id | category_id | amount | occurred_on | description | status |
|---:|---:|---:|---:|---|---|---|
| 46 | 101 | 1 | 850.00 | 2026-10-01 | Q15 disposable CRUD test | draft |

### 3. Create and Read in CRUD

- **Create:** The `INSERT` statement created a new expense record in the `org.expenses` table.
- **RETURNING:** Returned the automatically generated primary key and selected values immediately after insertion.
- **Read:** The `SELECT` statement retrieved the newly inserted record using `expense_id = 46`.

This demonstrates the Create and Read operations of CRUD (Create, Read, Update and Delete).

# Question 16 – Update safely

**Update only the Q15 expense amount and description using its primary key. Return the changed row and confirm exactly one row changed. Explain the risk of an UPDATE without a restrictive WHERE.**

**Submit:** UPDATE RETURNING and before/after evidence.

## 1. Before update

The original Q15 expense was:

| expense_id | amount | description | status |
|---:|---:|---|---|
| 46 | 850.00 | Q15 disposable CRUD test | draft |

## 2. UPDATE RETURNING

```sql
UPDATE org.expenses
SET
    amount = 950.00,
    description = 'Q16 updated disposable CRUD test'
WHERE expense_id = 46
RETURNING
    expense_id,
    employee_id,
    category_id,
    amount,
    occurred_on,
    description,
    status;
```

## 3. Returned row

| expense_id | employee_id | category_id | amount | occurred_on | description | status |
|---:|---:|---:|---:|---|---|---|
| 46 | 101 | 1 | 950.00 | 2026-10-01 | Q16 updated disposable CRUD test | draft |

**Execution evidence:**
- Query runtime: 63 msec
- Rows affected: 1
- PostgreSQL message: `1 rows affected.`

Exactly one row was updated.

## 4. Risk of UPDATE without a restrictive WHERE

An UPDATE statement without a WHERE condition updates every row in the table. This could unintentionally change all expense amounts and descriptions.

Using `WHERE expense_id = 46` restricts the update to the intended expense through its primary key.

# Question 17 – Delete safely

**Delete only the disposable Q15 expense and verify it is absent. Compare DELETE, TRUNCATE and DROP by purpose and effects. Demonstrate TRUNCATE and DROP only on a scratch table and explain PostgreSQL rollback behavior for these table operations.**

**Submit:** DELETE evidence and a reversible scratch-table experiment.

## 1. Delete only the Q15 expense

```sql
DELETE FROM org.expenses
WHERE expense_id = 46
RETURNING
    expense_id,
    employee_id,
    amount,
    description,
    status;
```

**Returned deleted row:**

| expense_id | employee_id | amount | description | status |
|---:|---:|---:|---|---|
| 46 | 101 | 950.00 | Q16 updated disposable CRUD test | draft |

## 2. Verify deletion

```sql
SELECT
    expense_id,
    employee_id,
    amount,
    description,
    status
FROM org.expenses
WHERE expense_id = 46;
```

**Result:** No rows returned. This confirms that expense `46` was deleted.

## 3. Compare DELETE, TRUNCATE and DROP

| Command | Purpose | Effect |
|---|---|---|
| `DELETE` | Remove selected rows | Removes rows, supports `WHERE`, and preserves table structure. |
| `TRUNCATE` | Remove all rows | Removes all rows efficiently and preserves table structure. |
| `DROP` | Remove a table | Removes the table structure and its data. |

## 4. TRUNCATE demonstration

Created a temporary scratch table and inserted two records.

```sql
CREATE TEMP TABLE q17_scratch (
    id INTEGER PRIMARY KEY,
    note TEXT
);

INSERT INTO q17_scratch (id, note)
VALUES
    (1, 'Scratch record one'),
    (2, 'Scratch record two');

TRUNCATE TABLE q17_scratch;

SELECT * FROM q17_scratch;
```

**Result:** The SELECT returned no rows. The table remained available, but its records were removed.

## 5. DROP demonstration

```sql
DROP TABLE q17_scratch;

SELECT to_regclass('pg_temp.q17_scratch');
```

**Result:** `NULL`, confirming that the temporary table no longer existed.

## 6. PostgreSQL rollback demonstration

### Rollback of table creation and TRUNCATE

A temporary table was created, populated, truncated and then rolled back.

```sql
BEGIN;

CREATE TEMP TABLE q17_rollback_test (
    id INTEGER PRIMARY KEY,
    note TEXT
);

INSERT INTO q17_rollback_test (id, note)
VALUES (1, 'Rollback test record');

TRUNCATE TABLE q17_rollback_test;

SELECT * FROM q17_rollback_test;

ROLLBACK;
```

Verification:

```sql
SELECT to_regclass('pg_temp.q17_rollback_test');
```

**Result:** `NULL`. The table creation and its changes were rolled back.

### Rollback of DROP

A temporary table was created and dropped inside a transaction, followed by `ROLLBACK`.

```sql
BEGIN;

CREATE TEMP TABLE q17_drop_test (
    id INTEGER PRIMARY KEY,
    note TEXT
);

INSERT INTO q17_drop_test (id, note)
VALUES (1, 'Test DROP rollback');

DROP TABLE q17_drop_test;

ROLLBACK;

SELECT to_regclass('pg_temp.q17_drop_test');
```

**Result:** `NULL`. Both the table creation and DROP operation were rolled back.

### Rollback of TRUNCATE and restoration of rows

Created a temporary table containing two records:

```sql
CREATE TEMP TABLE q17_truncate_test (
    id INTEGER PRIMARY KEY,
    note TEXT
);

INSERT INTO q17_truncate_test (id, note)
VALUES
    (1, 'First record'),
    (2, 'Second record');
```

Executed TRUNCATE inside a transaction:

```sql
BEGIN;

TRUNCATE TABLE q17_truncate_test;

SELECT * FROM q17_truncate_test;

ROLLBACK;

SELECT * FROM q17_truncate_test
ORDER BY id;
```

**Final output after ROLLBACK:**

| id | note |
|---:|---|
| 1 | First record |
| 2 | Second record |

Both records were restored, demonstrating that PostgreSQL can roll back TRUNCATE.

## 7. PostgreSQL rollback behavior

PostgreSQL supports transactional rollback for `DELETE`, `TRUNCATE` and `DROP TABLE`. When these operations occur inside an uncommitted transaction, `ROLLBACK` reverses their effects.

- `DELETE`: deleted rows can be restored.
- `TRUNCATE`: truncated rows can be restored.
- `DROP TABLE`: the dropped table can be restored.

These demonstrations used temporary scratch tables for TRUNCATE and DROP, leaving the actual business tables unaffected.

## Question 18 – Alter the schema

**Question**

18 Alter the schema

Add an optional receipt_reference TEXT column to expenses with ALTER TABLE. Insert and retrieve one sample reference. Explain a data-migration step that would be required before making an existing nullable column NOT NULL.

**Submit:** ALTER SQL and validation; preserve this column for later exercises.

### 1. Add the optional column

The column already existed in the database, so the ALTER TABLE statement was not executed again.

The following query verified its definition:

```sql
SELECT
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_schema = 'org'
  AND table_name = 'expenses'
  AND column_name = 'receipt_reference';
```

**Actual output:**

| column_name | data_type | is_nullable |
|---|---|---|
| receipt_reference | text | YES |

This confirms that `receipt_reference` is a nullable TEXT column.

### 2. Update an existing expense with a sample receipt reference

```sql
UPDATE org.expenses
SET receipt_reference = 'RCPT-Q18-001'
WHERE expense_id = 5
  AND receipt_reference IS NULL
RETURNING
    expense_id,
    description,
    receipt_reference;
```

**Actual output:**

| expense_id | description | receipt_reference |
|---:|---|---|
| 5 | Software subscription | RCPT-Q18-001 |

One row was returned.

### 3. Retrieve the saved receipt reference

```sql
SELECT
    expense_id,
    description,
    receipt_reference
FROM org.expenses
WHERE expense_id = 5;
```

**Actual output:**

| expense_id | description | receipt_reference |
|---:|---|---|
| 5 | Software subscription | RCPT-Q18-001 |

The SELECT query successfully retrieved the saved receipt reference.

### 4. Data migration before applying NOT NULL

Before changing an existing nullable column to NOT NULL, existing NULL values must be addressed.

The migration process should:

1. Identify rows containing NULL values.
2. Backfill those rows with valid values according to an approved migration rule.
3. Verify that no NULL values remain.
4. Apply the NOT NULL constraint.

Example of the final constraint change, after completing the migration:

```sql
ALTER TABLE org.expenses
ALTER COLUMN receipt_reference SET NOT NULL;
```

This statement is explanatory only and was not executed. The `receipt_reference` column remains nullable as required.

## Question 19 – String scalar functions

**Question**

19 String scalar functions

Produce an employee directory using UPPER(full_name), LOWER(email), LENGTH(full_name), and COALESCE(description, a chosen placeholder) in an expense listing. Explain that scalar expressions produce a value per input row.

**Submit:** Two queries and representative output including a NULL description.

### 1. Employee directory using string scalar functions

```sql
SELECT
    employee_id,
    UPPER(full_name) AS employee_name_upper,
    LOWER(email) AS email_lower,
    LENGTH(full_name) AS name_length
FROM org.employees
ORDER BY employee_id;
```

**Actual output:**

| employee_id | employee_name_upper | email_lower | name_length |
|---:|---|---|---:|
| 101 | RAHUL SHARMA | rahul@company.com | 12 |
| 102 | PRIYA VERMA | priya@company.com | 11 |
| 103 | AMIT KUMAR | amit@company.com | 10 |
| 104 | SNEHA SINGH | sneha@company.com | 11 |
| 105 | ARJUN DAS | arjun@company.com | 9 |
| 106 | NEHA GUPTA | neha@company.com | 10 |
| 107 | VIKRAM RAO | vikram@company.com | 10 |
| 108 | ANANYA ROY | ananya@company.com | 10 |
| 109 | KARAN MEHTA | karan@company.com | 11 |
| 110 | MEERA NAIR | meera@company.com | 10 |
| 111 | ROHAN DAS | rohan@company.com | 9 |
| 112 | ISHA PATEL | isha@company.com | 10 |

Explanation:

COALESCE(description, 'No description provided') returns the original description when it is not NULL. When the description is NULL, it returns the chosen placeholder instead.

3. Scalar expressions

Scalar expressions produce one value for each input row.

In the employee directory, the string functions calculate a result separately for every employee row. In the expense listing, COALESCE() produces a display value for every expense row.

These expressions do not combine multiple rows into a single result. They operate on individual row values.

## Question 20 – Numeric and date scalar functions

**Question**

20 Numeric and date scalar functions

Use ROUND on an expense calculation, EXTRACT for year/month, date_trunc for month buckets, and CASE for small, medium and large expense bands. Define band boundaries so every positive amount belongs to exactly one band.

**Submit:** Queries with boundary-value examples.

### 1. ROUND and EXTRACT

```sql
SELECT
    expense_id,
    amount,
    ROUND(amount * 1.18, 2) AS amount_with_tax,
    occurred_on,
    EXTRACT(YEAR FROM occurred_on) AS expense_year,
    EXTRACT(MONTH FROM occurred_on) AS expense_month
FROM org.expenses
ORDER BY expense_id
LIMIT 10;
```

The calculation uses an illustrative 18% addition and rounds the result to two decimal places.

**Actual representative output:**

| expense_id | amount | amount_with_tax | occurred_on | expense_year | expense_month |
|---:|---:|---:|---|---:|---:|
| 1 | 15000.00 | 17700.00 | 2026-07-02 | 2026 | 7 |
| 2 | 1200.00 | 1416.00 | 2026-07-04 | 2026 | 7 |
| 3 | 5000.00 | 5900.00 | 2026-07-06 | 2026 | 7 |
| 4 | 21200.00 | 25016.00 | 2026-07-08 | 2026 | 7 |
| 5 | 3000.00 | 3540.00 | 2026-07-10 | 2026 | 7 |
| 6 | 8000.00 | 9440.00 | 2026-07-12 | 2026 | 7 |
| 7 | 6500.00 | 7670.00 | 2026-07-14 | 2026 | 7 |
| 8 | 1800.00 | 2124.00 | 2026-07-16 | 2026 | 7 |
| 9 | 4200.00 | 4956.00 | 2026-07-18 | 2026 | 7 |
| 10 | 1500.00 | 1770.00 | 2026-07-20 | 2026 | 7 |

### 2. Monthly expense buckets using date_trunc

```sql
SELECT
    date_trunc('month', occurred_on)::date AS expense_month,
    COUNT(*) AS expense_count,
    SUM(amount) AS monthly_total
FROM org.expenses
GROUP BY date_trunc('month', occurred_on)
ORDER BY expense_month;
```

**Actual output:**

| expense_month | expense_count | monthly_total |
|---|---:|---:|
| 2026-07-01 | 12 | 79800.00 |
| 2026-08-01 | 14 | 93000.00 |
| 2026-09-01 | 16 | 113200.00 |

`date_trunc('month', occurred_on)` sets each date to the beginning of its month. GROUP BY then groups expenses by month, while COUNT and SUM calculate the number and total amount of expenses in each group.

### 3. Expense bands using CASE

The following boundaries are defined so that every positive expense belongs to exactly one band:

- Small: greater than ₹0 and up to ₹5,000.
- Medium: greater than ₹5,000 and up to ₹15,000.
- Large: greater than ₹15,000.

```sql
SELECT
    expense_id,
    amount,
    CASE
        WHEN amount > 0 AND amount <= 5000
            THEN 'Small'
        WHEN amount > 5000 AND amount <= 15000
            THEN 'Medium'
        WHEN amount > 15000
            THEN 'Large'
    END AS expense_band
FROM org.expenses
ORDER BY amount, expense_id;
```

**Actual boundary-value results:**

| Amount | Expense band |
|---:|---|
| 5000.00 | Small |
| 5100.00 | Medium |
| 15000.00 | Medium |
| 16000.00 | Large |

The complete query returned 42 expenses, classified into Small, Medium and Large bands.

The CASE conditions are mutually exclusive and cover every positive amount. The first band includes ₹5,000; the second begins above ₹5,000 and includes ₹15,000; the third begins above ₹15,000.

# Question 21 — Inner and left joins

## 1. INNER JOIN

```sql
SELECT
    e.expense_id,
    e.amount,
    e.occurred_on,
    emp.full_name AS employee_name,
    d.name AS department_name,
    c.name AS category_name
FROM org.expenses AS e
INNER JOIN org.employees AS emp
    ON e.employee_id = emp.employee_id
INNER JOIN org.departments AS d
    ON emp.department_id = d.department_id
INNER JOIN org.categories AS c
    ON e.category_id = c.category_id
ORDER BY e.expense_id;
```

**Actual result:** 42 rows.

The query lists each expense with its employee, department and category names. INNER JOIN returns only rows with matching records in all joined tables.

## 2. LEFT JOIN

```sql
SELECT
    emp.employee_id,
    emp.full_name AS employee_name,
    e.expense_id,
    e.amount,
    e.occurred_on,
    e.description
FROM org.employees AS emp
LEFT JOIN org.expenses AS e
    ON emp.employee_id = e.employee_id
ORDER BY emp.employee_id, e.expense_id;
```

**Actual result:** 43 rows.

The query retains every employee, including employees who have no matching expense.

**Highlighted employees with no expenses:**

| Employee ID | Employee name | Expense ID |
|---:|---|---|
| 110 | Meera Nair | NULL |
| 111 | Rohan Das | NULL |

## 3. Result cardinality

**INNER JOIN:** The result contains 42 rows, one for each expense. Each expense has matching employee, department and category records. The unique primary keys on the joined tables ensure that each expense matches one employee, one department and one category.

**LEFT JOIN:** The result contains 43 rows. Employees with multiple expenses appear in multiple rows. Employees without expenses still appear once, with NULL values for the expense columns.

The LEFT JOIN therefore preserves all 12 employees, while the INNER JOIN returns only matching expense records.

# Question 22 — Outer join filtering

**22 Outer join filtering**

Compare filtering approved expenses in a LEFT JOIN ON clause with filtering in WHERE. Explain which preserves employees with no approved expense. Use filtered derived tables and FULL OUTER JOIN to compare approved versus rejected category totals, retaining categories found on only one side; express an equivalent RIGHT JOIN example.

**Submit:** Queries, outputs and a precise explanation of NULL-extended rows.

## 1. LEFT JOIN with the approved filter in the ON clause

```sql
SELECT
    emp.employee_id,
    emp.full_name,
    e.expense_id,
    e.amount,
    e.status
FROM org.employees AS emp
LEFT JOIN org.expenses AS e
    ON emp.employee_id = e.employee_id
   AND e.status = 'approved'
ORDER BY emp.employee_id, e.expense_id;
```

**Output:** 25 rows.

The result contains 22 approved expense rows and three employees with no approved expenses:

| Employee ID | Employee name | Expense ID | Amount | Status |
|---:|---|---:|---:|---|
| 110 | Meera Nair | NULL | NULL | NULL |
| 111 | Rohan Das | NULL | NULL | NULL |
| 112 | Isha Patel | NULL | NULL | NULL |

The `ON` clause filters matching expense rows while preserving every employee from the left table. Employees without an approved expense remain in the result with NULL values for the expense columns.

## 2. LEFT JOIN with the approved filter in the WHERE clause

```sql
SELECT
    emp.employee_id,
    emp.full_name,
    e.expense_id,
    e.amount,
    e.status
FROM org.employees AS emp
LEFT JOIN org.expenses AS e
    ON emp.employee_id = e.employee_id
WHERE e.status = 'approved'
ORDER BY emp.employee_id, e.expense_id;
```

**Output:** 22 rows.

The result contains only employees with approved expenses. Employees 110, 111 and 112 are excluded.

The `WHERE` condition is evaluated after the join. For employees without an approved matching expense, `e.status` is NULL. The condition `e.status = 'approved'` does not evaluate to TRUE for those rows, so they are removed.

**Comparison:** Filtering in `ON` preserves employees without approved expenses. Filtering in `WHERE` removes them and makes this query behave like an INNER JOIN for the approved-status condition.

## 3. FULL OUTER JOIN using filtered derived tables

```sql
SELECT
    COALESCE(a.category_id, r.category_id) AS category_id,
    COALESCE(a.category_name, r.category_name) AS category_name,
    a.approved_total,
    r.rejected_total
FROM (
    SELECT
        c.category_id,
        c.name AS category_name,
        SUM(e.amount) AS approved_total
    FROM org.categories AS c
    INNER JOIN org.expenses AS e
        ON c.category_id = e.category_id
    WHERE e.status = 'approved'
    GROUP BY c.category_id, c.name
) AS a
FULL OUTER JOIN (
    SELECT
        c.category_id,
        c.name AS category_name,
        SUM(e.amount) AS rejected_total
    FROM org.categories AS c
    INNER JOIN org.expenses AS e
        ON c.category_id = e.category_id
    WHERE e.status = 'rejected'
    GROUP BY c.category_id, c.name
) AS r
    ON a.category_id = r.category_id
ORDER BY category_id;
```

**Actual output:**

| Category ID | Category | Approved total | Rejected total |
|---:|---|---:|---:|
| 1 | Travel | 49600.00 | 11700.00 |
| 2 | Food | 2800.00 | NULL |
| 3 | Accommodation | 25400.00 | NULL |
| 4 | Equipment | 107200.00 | NULL |
| 5 | Software | NULL | 5700.00 |
| 6 | Training | 35500.00 | NULL |
| 8 | Compliance | NULL | 2500.00 |

**Total rows: 7**

The FULL OUTER JOIN retains categories appearing in either derived table:

- Travel has both approved and rejected expenses.
- Food, Accommodation, Equipment and Training have approved totals but no rejected totals.
- Software and Compliance have rejected totals but no approved totals.

`COALESCE` selects the category ID and name from whichever derived table contains the matching category. The aggregate columns remain NULL when no matching category exists on that side.

## 4. RIGHT JOIN example

```sql
SELECT
    COALESCE(a.category_id, r.category_id) AS category_id,
    COALESCE(a.category_name, r.category_name) AS category_name,
    a.approved_total,
    r.rejected_total
FROM (
    SELECT
        c.category_id,
        c.name AS category_name,
        SUM(e.amount) AS approved_total
    FROM org.categories AS c
    INNER JOIN org.expenses AS e
        ON c.category_id = e.category_id
    WHERE e.status = 'approved'
    GROUP BY c.category_id, c.name
) AS a
RIGHT JOIN (
    SELECT
        c.category_id,
        c.name AS category_name,
        SUM(e.amount) AS rejected_total
    FROM org.categories AS c
    INNER JOIN org.expenses AS e
        ON c.category_id = e.category_id
    WHERE e.status = 'rejected'
    GROUP BY c.category_id, c.name
) AS r
    ON a.category_id = r.category_id
ORDER BY category_id;
```

**Actual output:**

| Category ID | Category | Approved total | Rejected total |
|---:|---|---:|---:|
| 1 | Travel | 49600.00 | 11700.00 |
| 5 | Software | NULL | 5700.00 |
| 8 | Compliance | NULL | 2500.00 |

**Total rows: 3**

This RIGHT JOIN preserves every category from the rejected-expenses derived table and includes matching approved totals. It excludes categories that appear only in the approved-expenses derived table.

## 5. Explanation of NULL-extended rows

A NULL-extended row is generated by an outer join when a row on the preserved side has no matching row on the other side.

- In the employee LEFT JOIN, employees without approved expenses are retained, and the expense columns contain NULL.
- In the FULL OUTER JOIN, categories missing from either derived table are retained, and the aggregate columns for the missing side contain NULL.
- In the RIGHT JOIN, every rejected category is retained, even when no approved category matches it.

A NULL in these results does not mean that the expense amount was zero. It means that no matching row existed on that side of the join.

# Question 23 — Self joins and hierarchy

**23 Self joins and hierarchy**

Show every employee and their manager using a self LEFT JOIN. Include top-level employees with NULL manager names. Explain why aliases are needed and why manager_id is a foreign key to the same table.

**Submit:** Query and hierarchy output covering at least three levels.

## 1. Self LEFT JOIN query

```sql
SELECT
    emp.employee_id,
    emp.full_name AS employee_name,
    emp.manager_id,
    mgr.full_name AS manager_name
FROM org.employees AS emp
LEFT JOIN org.employees AS mgr
    ON emp.manager_id = mgr.employee_id
ORDER BY emp.employee_id;
```

## 2. Actual hierarchy output

| Employee ID | Employee name | Manager ID | Manager name |
|---:|---|---:|---|
| 101 | Rahul Sharma | NULL | NULL |
| 102 | Priya Verma | 101 | Rahul Sharma |
| 103 | Amit Kumar | 101 | Rahul Sharma |
| 104 | Sneha Singh | 101 | Rahul Sharma |
| 105 | Arjun Das | 102 | Priya Verma |
| 106 | Neha Gupta | 102 | Priya Verma |
| 107 | Vikram Rao | 104 | Sneha Singh |
| 108 | Ananya Roy | 101 | Rahul Sharma |
| 109 | Karan Mehta | 108 | Ananya Roy |
| 110 | Meera Nair | NULL | NULL |
| 111 | Rohan Das | 106 | Neha Gupta |
| 112 | Isha Patel | 107 | Vikram Rao |

**Total employees: 12**

## 3. Hierarchy levels

The employee-manager relationships demonstrate four levels:

| Level | Employees |
|---|---|
| Level 1 — Top-level | Rahul Sharma (101), Meera Nair (110) |
| Level 2 | Priya Verma (102), Amit Kumar (103), Sneha Singh (104), Ananya Roy (108) |
| Level 3 | Arjun Das (105), Neha Gupta (106), Vikram Rao (107), Karan Mehta (109) |
| Level 4 | Rohan Das (111), Isha Patel (112) |

For example:

```text
Rahul Sharma (101)
    ├── Priya Verma (102)
    │     ├── Arjun Das (105)
    │     └── Neha Gupta (106)
    │            └── Rohan Das (111)
    ├── Amit Kumar (103)
    ├── Sneha Singh (104)
    │     └── Vikram Rao (107)
    │            └── Isha Patel (112)
    └── Ananya Roy (108)
          └── Karan Mehta (109)
```

Meera Nair (110) has no manager assigned.

## 4. Why aliases are needed

The `employees` table is used twice in the same query:

- `emp` identifies the employee whose information is being displayed.
- `mgr` identifies the manager record being matched.

Aliases distinguish the two roles of the same table and make the join condition clear:

```sql
ON emp.manager_id = mgr.employee_id
```

Without aliases, it would be ambiguous which instance of the employees table a column refers to.

## 5. Why manager_id is a self-referencing foreign key

The `manager_id` column in `org.employees` references `employee_id` in the same table.

Conceptually, the constraint is:

```sql
FOREIGN KEY (manager_id)
REFERENCES org.employees(employee_id)
```

This establishes a self-referencing relationship:

- An employee can report to another employee.
- One manager can supervise multiple employees.
- A manager must exist in the employees table.
- A NULL `manager_id` represents an employee without an assigned manager.

The foreign key maintains referential integrity by preventing a manager ID from referring to a nonexistent employee.

# Question 24 – Many-to-Many Relationships and CROSS JOINs

## Question

24 Many to many and cross joins

Join employee_projects to employees and projects to list assignments. Find unassigned employees with NOT EXISTS. CROSS JOIN departments and categories to generate a reporting grid; explain its row count before joining expense totals.

**Submit** Three queries and the expected grid-size calculation.

## 1. List employee–project assignments

```sql
SELECT
    ep.employee_id,
    e.full_name AS employee_name,
    ep.project_id,
    p.name AS project_name,
    ep.assigned_on
FROM org.employee_projects AS ep
INNER JOIN org.employees AS e
    ON ep.employee_id = e.employee_id
INNER JOIN org.projects AS p
    ON ep.project_id = p.project_id
ORDER BY ep.employee_id, ep.project_id;
```

**Verified output:** 12 project assignments across 9 employees.

The `INNER JOIN` operations match each assignment to its employee and project using their respective IDs. Only assignments with matching employee and project records are returned.

## 2. Find employees without project assignments

```sql
SELECT
    e.employee_id,
    e.full_name
FROM org.employees AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM org.employee_projects AS ep
    WHERE ep.employee_id = e.employee_id
)
ORDER BY e.employee_id;
```

**Verified output:**

| Employee ID | Employee name |
|---:|---|
| 109 | Karan Mehta |
| 110 | Meera Nair |
| 112 | Isha Patel |

`NOT EXISTS` checks whether an employee has no matching record in `org.employee_projects`. It returns only employees for whom the subquery finds no matching assignment.

## 3. Generate the department–category reporting grid and attach expense totals

First, the `CROSS JOIN` generates every department–category combination:

```sql
SELECT
    d.department_id,
    d.name AS department_name,
    c.category_id,
    c.name AS category_name
FROM org.departments AS d
CROSS JOIN org.categories AS c
ORDER BY d.department_id, c.category_id;
```

**Verified grid-size calculation:**

- Departments: 6
- Categories: 8
- Expected combinations: \(6 \times 8 = 48\)
- Actual returned rows: 48

Each department is paired with all eight categories.

To attach expense totals while preserving combinations without expenses, use the following query:

```sql
WITH reporting_grid AS (
    SELECT
        d.department_id,
        d.name AS department_name,
        c.category_id,
        c.name AS category_name
    FROM org.departments AS d
    CROSS JOIN org.categories AS c
),
expense_totals AS (
    SELECT
        emp.department_id,
        e.category_id,
        COUNT(e.expense_id) AS expense_count,
        SUM(e.amount) AS expense_total
    FROM org.employees AS emp
    INNER JOIN org.expenses AS e
        ON e.employee_id = emp.employee_id
    GROUP BY emp.department_id, e.category_id
)
SELECT
    g.department_id,
    g.department_name,
    g.category_id,
    g.category_name,
    COALESCE(et.expense_count, 0) AS expense_count,
    COALESCE(et.expense_total, 0.00) AS expense_total
FROM reporting_grid AS g
LEFT JOIN expense_totals AS et
    ON et.department_id = g.department_id
   AND et.category_id = g.category_id
ORDER BY g.department_id, g.category_id;
```

**Verified reporting output:**

- Returned rows: 48.
- IT, Human Resources, Finance and Marketing have expense totals in applicable categories.
- Operations and Research have zero expenses across all eight categories.
- Categories without expenses in a department remain visible with `expense_count = 0` and `expense_total = 0.00`.
- The report retains all 48 department–category combinations.

## Explanation

A many-to-many relationship allows one employee to work on multiple projects and one project to have multiple employees. The `org.employee_projects` junction table stores these relationships using `employee_id` and `project_id`.

`NOT EXISTS` identifies employees who have no associated project assignment.

A `CROSS JOIN` produces the Cartesian product of two tables. Therefore, six departments combined with eight categories produce 48 rows before expense totals are attached.

The reporting query uses a CTE to aggregate expenses by department and category. A `LEFT JOIN` then attaches those totals to the complete reporting grid. `COALESCE` replaces missing aggregate values with zero, preserving combinations that have no expenses.

# Question 25 – Aggregate Functions

## Question

25 Aggregate functions

Calculate COUNT(*), COUNT(description), SUM(amount), AVG(amount), MIN(amount) and MAX(amount) for expenses. Explain the count difference, NULL handling and the empty-set result; use COALESCE where a report should show zero.

**Submit** Aggregate output and one empty-filter experiment.

## 1. Aggregate calculations

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(description) AS descriptions_present,
    SUM(amount) AS total_amount,
    AVG(amount) AS average_amount,
    MIN(amount) AS minimum_amount,
    MAX(amount) AS maximum_amount
FROM org.expenses;
```

**Verified output:**

| Aggregate | Result |
|---|---:|
| COUNT(*) | 42 |
| COUNT(description) | 41 |
| SUM(amount) | 286,000.00 |
| AVG(amount) | 6,809.5238095238095238 |
| MIN(amount) | 1,200.00 |
| MAX(amount) | 30,000.00 |

### Explanation

- `COUNT(*)` counts all rows, including rows containing NULL values.
- `COUNT(description)` counts only rows where the description is not NULL.
- The difference of one confirms that one expense has a NULL description.
- `SUM(amount)` calculates the total expense amount.
- `AVG(amount)` calculates the average amount.
- `MIN(amount)` returns the smallest amount.
- `MAX(amount)` returns the largest amount.

Most aggregate functions ignore NULL input values. `COUNT(*)` is the exception because it counts rows rather than non-NULL column values.

## 2. Empty-set experiment

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(description) AS descriptions_present,
    SUM(amount) AS total_amount,
    COALESCE(SUM(amount), 0.00) AS total_amount_zero,
    AVG(amount) AS average_amount,
    MIN(amount) AS minimum_amount,
    MAX(amount) AS maximum_amount
FROM org.expenses
WHERE amount < 0;
```

**Verified output:**

| Aggregate | Result |
|---|---:|
| COUNT(*) | 0 |
| COUNT(description) | 0 |
| SUM(amount) | NULL |
| COALESCE(SUM(amount), 0.00) | 0.00 |
| AVG(amount) | NULL |
| MIN(amount) | NULL |
| MAX(amount) | NULL |

The filter `amount < 0` returned no rows because the expense amounts are positive.

### Empty-set behavior

When no rows match the filter:

- `COUNT(*)` returns zero.
- `COUNT(description)` returns zero.
- `SUM(amount)` returns NULL because there are no values to sum.
- `AVG(amount)`, `MIN(amount)` and `MAX(amount)` also return NULL.
- `COALESCE(SUM(amount), 0.00)` converts the NULL result into zero for reporting.

`COALESCE` is useful when a report should display zero instead of NULL for an empty total.

# Question 26 — Group by

Report expense count and total per category. Then group by department and month. Explain how GROUP BY changes row granularity and why selected nonaggregated expressions must be compatible with the grouping.

**Submit:** Two grouped queries with independently checked totals.

## 1. Expense count and total per category

### SQL query

```sql
SELECT
    c.category_id,
    c.name AS category_name,
    COUNT(e.expense_id) AS expense_count,
    COALESCE(SUM(e.amount), 0.00) AS total_amount
FROM org.categories AS c
LEFT JOIN org.expenses AS e
    ON c.category_id = e.category_id
GROUP BY
    c.category_id,
    c.name
ORDER BY
    c.category_id;
```

### Actual output

| Category ID | Category | Expense count | Total amount (₹) |
|---:|---|---:|---:|
| 1 | Travel | 8 | 65,800.00 |
| 2 | Food | 8 | 13,000.00 |
| 3 | Accommodation | 8 | 41,500.00 |
| 4 | Equipment | 5 | 107,200.00 |
| 5 | Software | 7 | 20,500.00 |
| 6 | Training | 5 | 35,500.00 |
| 7 | Other | 0 | 0.00 |
| 8 | Compliance | 1 | 2,500.00 |
| **Total** | | **42** | **286,000.00** |

### Explanation

- `LEFT JOIN` preserves categories even when they have no expenses.
- `COUNT(e.expense_id)` counts actual expense records and returns zero for a category without expenses.
- `SUM(e.amount)` calculates total spending for each category.
- `COALESCE` displays zero instead of NULL when a category has no expenses.
- `GROUP BY` creates one result row per category.

## 2. Expense count and total by department and month

### SQL query

```sql
SELECT
    d.department_id,
    d.name AS department_name,
    DATE_TRUNC('month', e.occurred_on)::date AS expense_month,
    COUNT(e.expense_id) AS expense_count,
    SUM(e.amount) AS total_amount
FROM org.departments AS d
INNER JOIN org.employees AS emp
    ON d.department_id = emp.department_id
INNER JOIN org.expenses AS e
    ON emp.employee_id = e.employee_id
GROUP BY
    d.department_id,
    d.name,
    DATE_TRUNC('month', e.occurred_on)
ORDER BY
    d.department_id,
    expense_month;
```

### Actual output

| Department | Month | Expense count | Total amount (₹) |
|---|---|---:|---:|
| IT | 2026-07-01 | 4 | 30,700.00 |
| IT | 2026-08-01 | 6 | 46,800.00 |
| IT | 2026-09-01 | 4 | 39,600.00 |
| Human Resources | 2026-07-01 | 4 | 13,700.00 |
| Human Resources | 2026-08-01 | 3 | 12,500.00 |
| Human Resources | 2026-09-01 | 3 | 17,000.00 |
| Finance | 2026-07-01 | 2 | 23,000.00 |
| Finance | 2026-08-01 | 3 | 10,200.00 |
| Finance | 2026-09-01 | 5 | 25,600.00 |
| Marketing | 2026-07-01 | 2 | 12,400.00 |
| Marketing | 2026-08-01 | 2 | 23,500.00 |
| Marketing | 2026-09-01 | 4 | 31,000.00 |
| **Total** | | **42** | **286,000.00** |

### Explanation

- The joins connect departments to employees and employees to their expenses.
- `DATE_TRUNC('month', e.occurred_on)` groups dates into calendar months.
- `GROUP BY` creates one result row for each department-month combination containing expenses.
- `COUNT` calculates the number of expenses in each group.
- `SUM` calculates the total spending in each group.

## 3. Independent verification of totals

The department/month results reconcile with the previously verified monthly totals:

| Month | Expense count | Total amount (₹) |
|---|---:|---:|
| July 2026 | 12 | 79,800.00 |
| August 2026 | 14 | 93,000.00 |
| September 2026 | 16 | 113,200.00 |
| **Total** | **42** | **286,000.00** |

The category and department/month reports both match the overall expense count and total from the aggregate query in Question 25.

## 4. How GROUP BY changes row granularity

Row granularity describes what one row in a query result represents.

Without `GROUP BY`, an expense listing generally returns one row per expense.

When grouping by category, the result changes to one row per category.

When grouping by department and month, the result changes to one row per department-month combination.

Aggregate functions such as `COUNT` and `SUM` calculate values within each group.

### Why nonaggregated expressions must be compatible with GROUP BY

Every selected expression must either:

1. Be included in the `GROUP BY` expressions, or
2. Be calculated using an aggregate function, such as `COUNT`, `SUM`, `AVG`, `MIN` or `MAX`.

For example, the category query selects `category_id` and `name`, so both are included in `GROUP BY`.

The department/month query selects `department_id`, `department_name` and the month expression, so those expressions are included in `GROUP BY`.

This ensures that each output row represents a well-defined group rather than an arbitrary value from one of its rows.

# Question 27 — Having and query order

Show categories with more than two expenses and total spend above 1000, counting only submitted or approved rows. Use WHERE before grouping and HAVING afterward. Describe conceptual processing as FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT; distinguish it from physical execution.

**Submit:** Query and a short WHERE versus HAVING explanation.

## 1. SQL query

```sql
SELECT
    c.category_id,
    c.name AS category_name,
    COUNT(e.expense_id) AS expense_count,
    SUM(e.amount) AS total_amount
FROM org.categories AS c
INNER JOIN org.expenses AS e
    ON c.category_id = e.category_id
WHERE e.status IN ('submitted', 'approved')
GROUP BY
    c.category_id,
    c.name
HAVING
    COUNT(e.expense_id) > 2
    AND SUM(e.amount) > 1000
ORDER BY
    total_amount DESC;
```

## 2. Actual output

| Category ID | Category | Expense count | Total amount (₹) |
|---:|---|---:|---:|
| 4 | Equipment | 5 | 107,200.00 |
| 1 | Travel | 6 | 54,100.00 |
| 3 | Accommodation | 7 | 36,600.00 |
| 6 | Training | 5 | 35,500.00 |
| 2 | Food | 7 | 10,900.00 |
| **Total** | | **30** | **244,300.00** |

All five categories have more than two submitted or approved expenses and total spending above ₹1,000.

## 3. WHERE versus HAVING

**WHERE** filters individual rows before grouping and aggregation.

In this query:

```sql
WHERE e.status IN ('submitted', 'approved')
```

Only expenses with submitted or approved status are included in the groups.

**HAVING** filters groups after aggregation.

In this query:

```sql
HAVING
    COUNT(e.expense_id) > 2
    AND SUM(e.amount) > 1000
```

Only categories satisfying both aggregate conditions appear in the result.

The main difference is that WHERE filters rows, while HAVING filters groups.

## 4. Conceptual SQL processing order

The conceptual logical processing order is:

| Order | Clause | Purpose |
|---:|---|---|
| 1 | FROM / JOIN | Identify and combine source tables. |
| 2 | WHERE | Filter individual rows. |
| 3 | GROUP BY | Divide rows into groups. |
| 4 | HAVING | Filter groups using aggregate conditions. |
| 5 | SELECT | Calculate and return selected expressions. |
| 6 | DISTINCT | Remove duplicate result rows when specified. |
| 7 | ORDER BY | Sort the result. |
| 8 | LIMIT | Restrict the number of returned rows. |

## 5. Conceptual order versus physical execution

Conceptual processing order explains the logical meaning of a SQL query. It helps us understand why WHERE filters before aggregation and HAVING filters after aggregation.

Physical execution is how PostgreSQL actually executes the query. PostgreSQL's query planner may choose different operations and execution strategies, such as sequential scans, index scans, join algorithms and aggregation methods, to improve performance.

Therefore, the physical execution plan does not have to follow the conceptual processing order literally.

# Question 28 — Subqueries and existence

Find expenses above the overall average using a scalar subquery. Find employees without expenses using NOT EXISTS. Explain why NOT IN can behave unexpectedly when its subquery returns NULL, with a small scratch example.

**Submit:** Two business queries and a reproducible NULL example.

## 1. Expenses above the overall average

**SQL query**

```sql
SELECT
    expense_id,
    employee_id,
    category_id,
    amount,
    occurred_on,
    description,
    status
FROM org.expenses
WHERE amount > (
    SELECT AVG(amount)
    FROM org.expenses
)
ORDER BY
    amount DESC,
    expense_id;
```

**Verified output**

| Expense ID | Employee ID | Category ID | Amount | Date | Description | Status |
|---:|---:|---:|---:|---|---|---|
| 24 | 101 | 4 | 30000.00 | 2026-09-08 | Workstation purchase | approved |
| 34 | 102 | 4 | 22000.00 | 2026-08-24 | New monitor | approved |
| 4 | 104 | 4 | 21200.00 | 2026-07-08 | Laptop purchase | approved |
| 14 | 109 | 4 | 18000.00 | 2026-08-08 | Office equipment | approved |
| 40 | 108 | 4 | 16000.00 | 2026-09-28 | Marketing equipment | approved |
| 1 | 101 | 1 | 15000.00 | 2026-07-02 | Business flight | approved |
| 31 | 108 | 1 | 11000.00 | 2026-07-22 | Client visit travel | approved |
| 21 | 107 | 1 | 9000.00 | 2026-09-02 | Business travel | approved |
| 6 | 101 | 6 | 8000.00 | 2026-07-12 | Cloud training | approved |
| 37 | 105 | 1 | 7600.00 | 2026-09-22 | Airport transport | approved |
| 26 | 103 | 6 | 7500.00 | 2026-09-12 | Leadership training | approved |
| 41 | 109 | 6 | 7200.00 | 2026-09-30 | Marketing training | approved |
| 11 | 106 | 1 | 7000.00 | 2026-08-02 | Train tickets | approved |

**Verified result:** 13 expenses above the overall average of approximately ₹6,809.52.

**Explanation:** The inner query calculates `AVG(amount)` across all expenses and returns one scalar value. The outer query compares each expense amount against that value and returns only expenses above the average.

## 2. Employees without expenses using NOT EXISTS

**SQL query**

```sql
SELECT
    e.employee_id,
    e.full_name
FROM org.employees AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM org.expenses AS ex
    WHERE ex.employee_id = e.employee_id
)
ORDER BY
    e.employee_id;
```

**Verified output**

| Employee ID | Employee name |
|---:|---|
| 110 | Meera Nair |
| 111 | Rohan Das |

**Explanation:** The correlated subquery checks whether an expense exists for each employee. `NOT EXISTS` returns an employee only when the subquery finds no matching expense.

## 3. NOT IN and NULL behaviour

The following scratch example uses CTEs and does not create or modify permanent database tables.

**SQL query**

```sql
WITH sample_employees(employee_id) AS (
    VALUES (101), (102), (103)
),
sample_expenses(employee_id) AS (
    VALUES (101), (NULL::integer)
)
SELECT
    e.employee_id,
    e.employee_id NOT IN (
        SELECT se.employee_id
        FROM sample_expenses AS se
    ) AS not_in_result,
    NOT EXISTS (
        SELECT 1
        FROM sample_expenses AS se
        WHERE se.employee_id = e.employee_id
    ) AS not_exists_result
FROM sample_employees AS e
ORDER BY e.employee_id;
```

**Verified output**

| Employee ID | NOT IN result | NOT EXISTS result |
|---:|---|---|
| 101 | FALSE | FALSE |
| 102 | NULL (blank in pgAdmin) | TRUE |
| 103 | NULL (blank in pgAdmin) | TRUE |

**Explanation:**

`NOT IN` compares an employee ID against every value returned by the subquery. When the subquery contains `NULL`, an unmatched employee's comparison produces `UNKNOWN`, not `TRUE`.

SQL's three-valued logic includes `TRUE`, `FALSE` and `UNKNOWN`. A `WHERE` clause retains only rows for which its condition is `TRUE`, so the unmatched employees are not returned by `NOT IN` in this example.

`NOT EXISTS` checks whether a matching row exists. It is unaffected by an unrelated `NULL` in the subquery, so employees 102 and 103 correctly produce `TRUE`.

**Practical distinction:** `NOT EXISTS` is generally safer than `NOT IN` when the subquery column might contain `NULL` values.

# Question 29 — CTEs and relational closure

Use a CTE to calculate department totals and return departments above the average department total, including zero-spend departments in the average. Explain relational closure and composability; distinguish SQL bags/NULL from mathematical relations and distinguish relational closure from Q5 attribute closure.

**Submit:** CTE query, output and a brief conceptual comparison.

## 1. CTE query

```sql
WITH department_totals AS (
    SELECT
        d.department_id,
        d.name AS department_name,
        COUNT(e.expense_id) AS expense_count,
        COALESCE(SUM(e.amount), 0.00) AS total_amount
    FROM org.departments AS d
    LEFT JOIN org.employees AS emp
        ON d.department_id = emp.department_id
    LEFT JOIN org.expenses AS e
        ON emp.employee_id = e.employee_id
    GROUP BY
        d.department_id,
        d.name
)
SELECT
    department_id,
    department_name,
    expense_count,
    total_amount
FROM department_totals
WHERE total_amount > (
    SELECT AVG(total_amount)
    FROM department_totals
)
ORDER BY total_amount DESC;
```

## 2. Verified output

| Department ID | Department | Expense count | Total amount |
|---:|---|---:|---:|
| 1 | IT | 14 | 117100.00 |
| 4 | Marketing | 8 | 66900.00 |
| 3 | Finance | 10 | 58800.00 |

**Average department spend:** ₹47,666.67.

**Verification:**
- Total expense count across departments: 42.
- Total expense amount across departments: ₹286,000.00.
- All six departments participate in the average calculation.
- Departments with no expenses receive a count of zero and a total of zero through `COUNT` and `COALESCE`.
- Only departments with totals greater than ₹47,666.67 appear in the final result.

## 3. CTE and composability

A Common Table Expression (CTE) is a named temporary result defined using `WITH`. It is available to the statement that follows it.

In this query, `department_totals` calculates the expense count and total amount for each department. The outer query then uses that result to calculate the average and filter departments above it.

**Composability** means that the result of one relational operation can be used as the input to another operation. Here, the department aggregation is composed with an average calculation and a filtering operation.

## 4. Relational closure

Relational closure is the principle that a relational operation produces a relation that can be used as input to another relational operation.

For example:
- A join produces a result that can be grouped.
- Grouping produces a result that can be filtered.
- A CTE can expose that result to another query.

This allows complex database queries to be constructed from smaller operations.

## 5. SQL bags and NULL compared with mathematical relations

In classical relational theory, relations are sets of tuples:
- Duplicate tuples are not retained.
- NULL is not part of the ordinary classical relational model.

SQL commonly uses **bag (multiset) semantics**:
- Duplicate rows can appear unless `DISTINCT` is specified.
- NULL represents missing or unknown information.
- Comparisons involving NULL can produce UNKNOWN rather than TRUE or FALSE.

In this exercise, `COUNT(e.expense_id)` avoids counting the NULL-extended rows produced by the LEFT JOIN. `COALESCE(SUM(e.amount), 0.00)` ensures that departments without expenses have a zero total.

## 6. Relational closure versus Q5 attribute closure

These are different database concepts.

**Relational closure (Q29):**

Describes how relational operations produce results that can be used by further relational operations. It concerns composing queries and their results.

**Attribute closure (Q5):**

Calculates all attributes functionally determined by a given set of attributes under a set of functional dependencies. It is used to identify candidate keys and reason about normalization.

For Q5, the relation was:

`R(employee_id, email, department_id, department_name)`

Functional dependencies:

- `employee_id → email, department_id`
- `email → employee_id`
- `department_id → department_name`

The attribute closures are:

| Attribute set | Closure |
|---|---|
| employee_id | employee_id, email, department_id, department_name |
| email | email, employee_id, department_id, department_name |
| department_id | department_id, department_name |

Therefore, `employee_id` and `email` are candidate keys because each determines all attributes and is minimal.

**Key distinction:** Relational closure concerns the composability of relational operations; attribute closure concerns functional dependencies and candidate-key identification.

# Question 30 — Views and zero totals

Create `org.v_department_spend` exposing department ID/name, expense count and total amount, including zero-spend departments. Use `COUNT(expense_id)` and `COALESCE` appropriately. Explain the view as an external representation; avoid multiplying totals by joining project assignments.

**Submit:** CREATE VIEW and a check that summed view totals equal base expense totals.

## 1. Create the view

```sql
CREATE OR REPLACE VIEW org.v_department_spend AS
SELECT
    d.department_id,
    d.name AS department_name,
    COUNT(e.expense_id) AS expense_count,
    COALESCE(SUM(e.amount), 0.00) AS total_amount
FROM org.departments AS d
LEFT JOIN org.employees AS emp
    ON d.department_id = emp.department_id
LEFT JOIN org.expenses AS e
    ON emp.employee_id = e.employee_id
GROUP BY
    d.department_id,
    d.name;
```

**Execution result:** `CREATE VIEW` — Query returned successfully.

## 2. Retrieve department spending

```sql
SELECT
    department_id,
    department_name,
    expense_count,
    total_amount
FROM org.v_department_spend
ORDER BY department_id;
```

**Actual output:**

| Department ID | Department | Expense count | Total amount |
|---:|---|---:|---:|
| 1 | IT | 14 | 117100.00 |
| 2 | Human Resources | 10 | 43200.00 |
| 3 | Finance | 10 | 58800.00 |
| 4 | Marketing | 8 | 66900.00 |
| 5 | Operations | 0 | 0.00 |
| 6 | Research | 0 | 0.00 |

The view includes all six departments, including Operations and Research, which have no expenses.

## 3. Verify view totals against base expenses

```sql
SELECT
    (SELECT SUM(total_amount)
     FROM org.v_department_spend) AS view_total,

    (SELECT SUM(amount)
     FROM org.expenses) AS base_expense_total,

    (SELECT SUM(total_amount)
     FROM org.v_department_spend)
      =
    (SELECT SUM(amount)
     FROM org.expenses) AS totals_match;
```

**Actual verification output:**

| View total | Base expense total | Totals match |
|---:|---:|---|
| 286000.00 | 286000.00 | TRUE |

Both totals match exactly: ₹286,000.00.

## 4. Explanation

A **view** is a named, stored SQL query that provides an external representation of underlying database tables. It behaves like a virtual table and normally does not store a separate copy of the query results.

The view simplifies reporting because users can retrieve department spending without repeatedly writing the underlying joins and aggregate expressions.

- `LEFT JOIN` preserves departments even when they have no employees or expenses.
- `COUNT(e.expense_id)` counts actual expense records. It returns zero when no matching expense exists.
- `COALESCE(SUM(e.amount), 0.00)` replaces a NULL aggregate result with zero.
- `GROUP BY` produces one result row per department.

The view joins departments, employees and expenses only. It deliberately avoids joining `employee_projects` or `projects`. Since an employee can belong to multiple projects, joining project assignments could duplicate expense rows and incorrectly multiply department totals.

The reconciliation confirms that the view total equals the base expense total.

# Question 31 — ACID

Explain atomicity, consistency, isolation and durability using expense creation and audit history. For each property, state a failure scenario and what protects it. Distinguish database consistency rules from the claim that all business logic is automatically correct.

**Submit:** Four scenario explanations connected to the application.

## 1. Atomicity

**Meaning:** A transaction happens completely or not at all.

- **Failure scenario:** An expense is inserted, but its audit record fails to be created.
- **Protection:** PostgreSQL transactions and rollback ensure the expense insertion and audit insertion are treated as one unit.
- **Expected result:** Neither change is committed. The database does not retain a partially completed operation.

## 2. Consistency

**Meaning:** A committed transaction must preserve the database's defined integrity rules.

- **Failure scenario:** A user attempts to insert an expense with a negative amount or an invalid employee reference.
- **Protection:** Database constraints such as `CHECK (amount > 0)`, `NOT NULL`, foreign keys and status checks reject invalid data.
- **Expected result:** Invalid data cannot be committed, preserving the defined database rules.

## 3. Isolation

**Meaning:** Concurrent transactions should not interfere in ways that produce invalid results.

- **Failure scenario:** Two users read the same expense and update it concurrently. One user's change might otherwise overwrite the other's.
- **Protection:** PostgreSQL MVCC, transaction isolation levels and row-level locks help control concurrent access.
- **Expected result:** Transactions follow the selected isolation rules, with blocking or retry where necessary.

## 4. Durability

**Meaning:** Once a transaction is committed, its changes survive a system failure.

- **Failure scenario:** The database server shuts down unexpectedly immediately after an expense transaction commits.
- **Protection:** PostgreSQL's write-ahead logging (WAL) and recovery mechanisms protect committed changes.
- **Expected result:** Committed expense and audit records are recovered after restart.

## Database consistency versus business correctness

Database consistency does not mean that all business logic is automatically correct.

For example, PostgreSQL can enforce that an expense amount is positive and that its employee reference exists. However, it cannot automatically determine whether the expense is genuinely business-related or whether the employee selected the correct category.

Those rules require appropriate application logic, database procedures, triggers or business approval processes.

ACID protects transaction reliability and database integrity rules, but it does not guarantee that every business decision is correct.

# Question 32 — Transactions and rollback

**Question**

Begin a transaction, insert an expense, make an invalid related change, and recover with ROLLBACK. Repeat a valid multi-step operation and COMMIT. Verify that the failed transaction leaves no partial business changes.

**Submit:** SQL transcript and before/after queries.

## 1. Initial baseline

```sql
SELECT
    COUNT(*) AS expense_count,
    SUM(amount) AS total_amount
FROM org.expenses;
```

**Actual output:**

| Expense count | Total amount |
|---:|---:|
| 42 | 286000.00 |

## 2. Failed transaction and rollback

Started a transaction and inserted a valid expense:

```sql
BEGIN;

INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, 123.45, DATE '2026-09-30',
     'Q32 rollback test', 'draft')
RETURNING
    expense_id, employee_id, category_id,
    amount, description, status;
```

**Actual returned row:** Expense ID `47`, amount `123.45`, status `draft`.

Attempted an invalid category update:

```sql
UPDATE org.expenses
SET category_id = 999999
WHERE expense_id = 47;
```

**Actual error:**

```text
ERROR: insert or update on table "expenses"
violates foreign key constraint "fk_expense_category"

Key (category_id)=(999999) is not present
in table "categories".

SQL state: 23503
```

PostgreSQL marked the transaction as aborted.

Recovered using:

```sql
ROLLBACK;
```

Verified that the inserted record was removed:

```sql
SELECT *
FROM org.expenses
WHERE expense_id = 47;
```

**Actual output:** No rows.

Verified the baseline:

| Expense count | Total amount |
|---:|---:|
| 42 | 286000.00 |

## 3. Valid multi-step transaction and commit

Started another transaction and inserted a valid expense:

```sql
BEGIN;

INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, 234.56, DATE '2026-09-30',
     'Q32 multi-step initial entry', 'draft')
RETURNING
    expense_id, amount, description, status;
```

**Actual returned row:** Expense ID `48`, amount `234.56`, initial description `Q32 multi-step initial entry`.

Updated the same expense within the transaction:

```sql
UPDATE org.expenses
SET description = 'Q32 multi-step committed entry'
WHERE expense_id = 48
RETURNING
    expense_id, amount, description, status;
```

**Actual returned row:**

| Expense ID | Amount | Description | Status |
|---:|---:|---|---|
| 48 | 234.56 | Q32 multi-step committed entry | draft |

Committed both operations:

```sql
COMMIT;
```

Verified the committed record:

```sql
SELECT
    expense_id,
    employee_id,
    category_id,
    amount,
    occurred_on,
    description,
    status
FROM org.expenses
WHERE expense_id = 48;
```

**Actual output:** Expense `48` existed with amount `234.56` and the updated description.

The committed totals were:

| Expense count | Total amount |
|---:|---:|
| 43 | 286234.56 |

## 4. Disposable record cleanup

Removed the Q32 test expense:

```sql
DELETE FROM org.expenses
WHERE expense_id = 48
  AND description = 'Q32 multi-step committed entry'
RETURNING expense_id, amount, description;
```

**Actual output:** One deleted row, expense ID `48`.

Verified that neither test record remained:

```sql
SELECT *
FROM org.expenses
WHERE expense_id IN (47, 48);
```

**Actual output:** No rows.

## 5. Final baseline verification

```sql
SELECT
    COUNT(*) AS expense_count,
    SUM(amount) AS total_amount
FROM org.expenses;
```

**Actual final output:**

| Expense count | Total amount |
|---:|---:|
| 42 | 286000.00 |

## 6. Transaction concepts demonstrated

- **BEGIN:** Starts an explicit transaction. Changes remain uncommitted until the transaction finishes.
- **ROLLBACK:** Cancels all changes made within the transaction, including earlier successful statements.
- **COMMIT:** Permanently saves all successful changes in the transaction.
- **Constraint enforcement:** The foreign-key constraint rejected the invalid category reference.
- **Aborted transaction:** After the constraint error, PostgreSQL required a rollback before normal operations could continue.
- **Atomicity:** The failed transaction left no partial expense record. The successful multi-step transaction committed both the INSERT and UPDATE together.

# Question

**33 Savepoints**

Begin a transaction, insert one valid disposable expense, create a savepoint, try an invalid amount, recover with ROLLBACK TO SAVEPOINT, and add a second valid expense before committing. Explain transaction-aborted behavior and remove disposable records afterward.

**Submit:** Transcript proving both valid inserts and no invalid insert.

## 1. Initial database state

Before the test, the database contained:

| Expense count | Total amount |
|---:|---:|
| 42 | 286000.00 |

## 2. Begin transaction and insert the first valid expense

```sql
BEGIN;

INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, 150.00, DATE '2026-09-30',
     'Q33 first valid savepoint test', 'draft')
RETURNING
    expense_id,
    employee_id,
    category_id,
    amount,
    description,
    status;
```

**Actual returned row:**

| expense_id | employee_id | category_id | amount | description | status |
|---:|---:|---:|---:|---|---|
| 49 | 101 | 1 | 150.00 | Q33 first valid savepoint test | draft |

## 3. Create a savepoint

```sql
SAVEPOINT before_invalid_amount;
```

**Actual result:** `SAVEPOINT` — Query returned successfully.

The savepoint marks the point to which the transaction can recover without losing the first valid insert.

## 4. Attempt an invalid amount

```sql
INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, -50.00, DATE '2026-09-30',
     'Q33 invalid amount test', 'draft')
RETURNING expense_id, amount, description;
```

**Actual error returned:**

```text
ERROR: current transaction is aborted, commands ignored
until end of transaction block

SQL state: 25P02
```

The `expenses_amount_check` constraint requires a positive amount. PostgreSQL's SQLSTATE `25P02` indicates that the transaction was already in an aborted state, so this statement was ignored. It is not the original CHECK constraint error.

## 5. Recover using the savepoint

```sql
ROLLBACK TO SAVEPOINT before_invalid_amount;
```

**Actual result:** `ROLLBACK` — Query returned successfully.

This recovered the transaction to the savepoint. The first valid insert, expense ID `49`, was preserved.

## 6. Insert the second valid expense

```sql
INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, 275.00, DATE '2026-09-30',
     'Q33 second valid savepoint test', 'draft')
RETURNING
    expense_id,
    employee_id,
    category_id,
    amount,
    description,
    status;
```

**Actual returned row:**

| expense_id | employee_id | category_id | amount | description | status |
|---:|---:|---:|---:|---|---|
| 51 | 101 | 1 | 275.00 | Q33 second valid savepoint test | draft |

## 7. Verify both valid inserts before committing

```sql
SELECT
    expense_id,
    amount,
    description,
    status
FROM org.expenses
WHERE expense_id IN (49, 51)
ORDER BY expense_id;
```

**Actual output:**

| expense_id | amount | description | status |
|---:|---:|---|---|
| 49 | 150.00 | Q33 first valid savepoint test | draft |
| 51 | 275.00 | Q33 second valid savepoint test | draft |

Both valid records were present. The invalid test record was not present.

## 8. Commit the transaction

```sql
COMMIT;
```

**Actual result:** `COMMIT` — Query returned successfully.

Both valid inserts were committed.

## 9. Verify committed records

```sql
SELECT
    expense_id,
    amount,
    description,
    status
FROM org.expenses
WHERE expense_id IN (49, 51)
ORDER BY expense_id;
```

**Actual output:** Both records remained present after committing:

- Expense ID `49`: 150.00
- Expense ID `51`: 275.00

## 10. Remove disposable records

```sql
DELETE FROM org.expenses
WHERE expense_id IN (49, 51)
RETURNING
    expense_id,
    amount,
    description;
```

**Actual deleted rows:**

| expense_id | amount | description |
|---:|---:|---|
| 49 | 150.00 | Q33 first valid savepoint test |
| 51 | 275.00 | Q33 second valid savepoint test |

Both disposable records were deleted.

## 11. Verify the restored database state

```sql
SELECT
    COUNT(*) AS expense_count,
    SUM(amount) AS total_amount
FROM org.expenses;
```

**Actual final output:**

| expense_count | total_amount |
|---:|---:|
| 42 | 286000.00 |

A separate query for expense IDs `49` and `51` returned no rows.

## 12. Transaction and savepoint explanation

- **Transaction:** A transaction groups database operations so they can be committed or rolled back together.
- **Savepoint:** A savepoint establishes an intermediate recovery point inside a transaction.
- **Transaction-aborted behavior:** When a statement fails inside a transaction, PostgreSQL marks the transaction as aborted. Further ordinary SQL statements cannot proceed until the transaction is rolled back or recovered to a savepoint.
- **ROLLBACK TO SAVEPOINT:** This undoes changes made after the savepoint and restores the transaction to a usable state, retaining changes made before the savepoint.
- **COMMIT:** This makes the valid changes permanent.
- **Cleanup:** The two disposable records were deleted, and the original expense count and total amount were verified.

The negative amount is prohibited by the database's positive-amount CHECK constraint. The recorded `25P02` error indicates that the transaction was already aborted when the attempted insert was processed; it does not independently demonstrate the original CHECK violation.

# Question 34 — Isolation and Concurrent Sessions

## Question

34 Isolation and concurrent sessions

In two connections, demonstrate Read Committed visibility before and after another transaction commits. Compare a Repeatable Read snapshot. Explain MVCC, why Read Uncommitted behaves as Read Committed in PostgreSQL, and why Serializable transactions may require a whole-transaction retry.

**Submit** Numbered two-session steps, observations and a level comparison.

---

## 1. Read Committed — Two-session demonstration

PostgreSQL uses Read Committed as its default transaction isolation level.

### Step 1 — Session A: Begin a transaction

```sql
BEGIN;

SELECT COUNT(*) AS expense_count
FROM org.expenses;
```

**Observed result:** 42 expenses.

### Step 2 — Session B: Insert an expense

```sql
BEGIN;

INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, 180.00, DATE '2026-09-30',
     'Q34 read committed visibility test', 'draft')
RETURNING expense_id, amount, description, status;
```

**Observed result:**

| expense_id | amount | description | status |
|---:|---:|---|---|
| 52 | 180.00 | Q34 read committed visibility test | draft |

Session B had not committed the transaction.

### Step 3 — Session A: Check visibility before commit

```sql
SELECT COUNT(*) AS expense_count
FROM org.expenses;

SELECT expense_id, amount, description
FROM org.expenses
WHERE expense_id = 52;
```

**Observed result:**
- Expense count remained 42.
- Expense ID 52 returned no rows.

Session A could not see Session B's uncommitted insert.

### Step 4 — Session B: Commit

```sql
COMMIT;
```

Session B committed successfully.

### Step 5 — Session A: Check visibility after commit

```sql
SELECT COUNT(*) AS expense_count
FROM org.expenses;

SELECT expense_id, amount, description
FROM org.expenses
WHERE expense_id = 52;
```

**Observed result:**
- Expense count: 43.
- Expense ID 52 became visible.

This demonstrates that Read Committed obtains a new snapshot for each statement. A transaction can see changes committed by another transaction when it executes a later statement.

Session A then ended its transaction:

```sql
COMMIT;
```

## 2. Repeatable Read — Two-session demonstration

### Step 6 — Session A: Begin a Repeatable Read transaction

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT COUNT(*) AS expense_count
FROM org.expenses;
```

**Observed result:** 43 expenses.

Session A established its transaction snapshot.

### Step 7 — Session B: Insert another expense

```sql
BEGIN;

INSERT INTO org.expenses
    (employee_id, category_id, amount, occurred_on, description, status)
VALUES
    (101, 1, 220.00, DATE '2026-09-30',
     'Q34 repeatable read visibility test', 'draft')
RETURNING expense_id, amount, description, status;
```

**Observed result:**

| expense_id | amount | description | status |
|---:|---:|---|---|
| 53 | 220.00 | Q34 repeatable read visibility test | draft |

Session B had not committed this insert.

### Step 8 — Session A: Check visibility before commit

```sql
SELECT COUNT(*) AS expense_count
FROM org.expenses;

SELECT expense_id, amount, description
FROM org.expenses
WHERE expense_id = 53;
```

**Observed result:**
- Expense count: 43.
- Expense ID 53 returned no rows.

### Step 9 — Session B: Commit

```sql
COMMIT;
```

Session B committed successfully.

### Step 10 — Session A: Check visibility after Session B commits

```sql
SELECT COUNT(*) AS expense_count
FROM org.expenses;

SELECT expense_id, amount, description
FROM org.expenses
WHERE expense_id = 53;
```

**Observed result:**
- Expense count remained 43.
- Expense ID 53 returned no rows.

Even after Session B committed, Session A continued using its original Repeatable Read snapshot.

### Step 11 — Session A: Commit and check again

```sql
COMMIT;

SELECT COUNT(*) AS expense_count
FROM org.expenses;

SELECT expense_id, amount, description
FROM org.expenses
WHERE expense_id = 53;
```

**Observed result:**
- Expense count: 44.
- Expense ID 53 was visible, with amount 220.00.

After the Repeatable Read transaction ended, the subsequent query could see the committed insert.

## 3. Observations

| Test | Session A result | Explanation |
|---|---|---|
| Read Committed, before Session B commits | 42; ID 52 invisible | Uncommitted changes are not visible |
| Read Committed, after Session B commits | 43; ID 52 visible | A later statement gets a fresh snapshot |
| Repeatable Read, initial snapshot | 43 | Snapshot established |
| Repeatable Read, before Session B commits | 43; ID 53 invisible | Uncommitted changes are not visible |
| Repeatable Read, after Session B commits | 43; ID 53 invisible | Existing transaction retains its snapshot |
| After Repeatable Read commits | 44; ID 53 visible | A subsequent statement can see the committed change |

## 4. Multi-Version Concurrency Control (MVCC)

MVCC stands for Multi-Version Concurrency Control.

PostgreSQL uses MVCC to manage concurrent transactions by maintaining different versions of rows.

When a transaction modifies a row, PostgreSQL creates a new row version rather than requiring every reader to wait for the writer to finish.

A transaction uses a snapshot to determine which row versions are visible to it.

For example:
- An uncommitted insert is invisible to another transaction.
- A committed insert becomes visible to a later Read Committed statement.
- A Repeatable Read transaction continues using its established snapshot.

MVCC helps readers and writers work concurrently while preserving transaction isolation. Readers generally do not block writers, and writers generally do not block ordinary readers.

## 5. Why Read Uncommitted behaves as Read Committed in PostgreSQL

SQL defines Read Uncommitted as an isolation level that may permit dirty reads.

A dirty read occurs when a transaction reads changes made by another transaction before those changes have been committed.

PostgreSQL does not allow dirty reads.

When Read Uncommitted is requested, PostgreSQL implements it as Read Committed instead.

Therefore, PostgreSQL transactions using either setting do not see another transaction's uncommitted changes.

## 6. Why Serializable transactions may require a whole-transaction retry

Serializable is PostgreSQL's strictest transaction isolation level.

It aims to make concurrent transactions behave as though they had executed one at a time in a serial order.

PostgreSQL uses Serializable Snapshot Isolation to detect dangerous concurrent execution patterns.

If PostgreSQL detects a serialization anomaly, it can abort one transaction with a serialization failure, commonly SQLSTATE `40001`.

The application must retry the **entire transaction**, starting from `BEGIN`, rather than retrying only the statement that failed.

This is necessary because earlier reads and decisions in the failed transaction may have been based on a snapshot that is no longer safe for a serial execution.

A typical retry structure is:

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- Read the required data.
-- Perform business validation.
-- Make the required changes.

COMMIT;
```

If a serialization failure occurs, roll back the failed transaction and execute the complete transaction again with fresh reads and validation.

## 7. Isolation-level comparison

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads | PostgreSQL behavior |
|---|---|---|---|---|
| Read Uncommitted | Not allowed | Possible | Possible | Behaves as Read Committed |
| Read Committed | Not allowed | Possible | Possible | New snapshot for each statement |
| Repeatable Read | Not allowed | Not allowed | Not allowed in PostgreSQL | Transaction-level snapshot |
| Serializable | Not allowed | Not allowed | Not allowed | Serializable execution; transactions may need retry |

PostgreSQL's Repeatable Read implementation also prevents phantom reads, providing stronger behavior than the minimum SQL-standard requirement for that level.

## 8. Cleanup and baseline verification

Both disposable records were removed after the demonstrations.

```sql
BEGIN;

DELETE FROM org.expenses
WHERE expense_id IN (52, 53)
RETURNING expense_id, amount, description;

COMMIT;
```

**Observed deleted records:**

| expense_id | amount | description |
|---:|---:|---|
| 52 | 180.00 | Q34 read committed visibility test |
| 53 | 220.00 | Q34 repeatable read visibility test |

Final verification:

```sql
SELECT
    COUNT(*) AS expense_count,
    SUM(amount) AS total_amount
FROM org.expenses;
```

**Actual final result:**

| expense_count | total_amount |
|---:|---:|
| 42 | 286000.00 |

The original expense count and total amount were restored.

# Question 35 — Row locks

In session A, lock a submitted expense using SELECT FOR UPDATE. In session B, try to update the same row with a short lock_timeout. Commit A and retry B. Explain blocking and a consistent lock order to reduce deadlock risk.

**Submit:** Two-session transcript and recovery; restore baseline state.

## 1. Two-session test

Selected submitted expense ID `3`.

Original row:

| expense_id | amount | description | status |
|---:|---:|---|---|
| 3 | 5000.00 | Hotel accommodation | submitted |

### 2. Session A — Acquire the row lock

Executed:

```sql
BEGIN;

SELECT
    expense_id,
    amount,
    description,
    status
FROM org.expenses
WHERE expense_id = 3
FOR UPDATE;
```

Result:

```text
3 | 5000.00 | Hotel accommodation | submitted
```

Session A retained the open transaction and its row lock.

### 3. Session B — Attempt an update

Executed while Session A held the lock:

```sql
BEGIN;

SET LOCAL lock_timeout = '2s';

UPDATE org.expenses
SET description = description
WHERE expense_id = 3;
```

Observed error:

```text
ERROR: canceling statement due to lock timeout
CONTEXT: while locking tuple (0,3) in relation "expenses"

SQL state: 55P03
```

This demonstrated that Session B could not acquire the required row lock before its timeout expired.

### 4. Session B — Recover

Executed:

```sql
ROLLBACK;
```

The failed transaction was rolled back, clearing its aborted state.

### 5. Session A — Release the lock

Executed:

```sql
COMMIT;
```

Session A committed and released its row lock.

### 6. Session B — Retry after the lock was released

Executed:

```sql
BEGIN;

SET LOCAL lock_timeout = '2s';

UPDATE org.expenses
SET description = description
WHERE expense_id = 3
RETURNING expense_id, amount, description, status;

COMMIT;
```

The retry completed successfully after Session A released the lock. The update deliberately retained the existing description.

## 7. Blocking and lock timeout

`SELECT ... FOR UPDATE` acquires a row-level lock on the selected expense. Another transaction attempting to update that row must wait until the first transaction commits or rolls back.

The `lock_timeout` setting limits how long a statement waits to acquire a lock. When the limit is exceeded, PostgreSQL cancels the statement and reports SQLSTATE `55P03` (`lock_not_available`).

The failed statement leaves its transaction in an aborted state. `ROLLBACK` is required before the session can start another transaction.

After Session A committed, Session B could retry and complete its update.

## 8. Consistent lock order and deadlock prevention

A deadlock can occur when two transactions hold locks that the other transaction needs.

For example:
- Transaction A locks expense 3 and then requests expense 8.
- Transaction B locks expense 8 and then requests expense 3.

Neither transaction can proceed without the other releasing its lock.

A consistent lock order reduces this risk. Transactions should acquire locks in the same predetermined order, such as ascending `expense_id`, and lock related tables in a consistent table order.

Example:

```sql
SELECT expense_id
FROM org.expenses
WHERE expense_id IN (3, 8)
ORDER BY expense_id
FOR UPDATE;
```

This encourages transactions to acquire the same rows in the same order. It reduces deadlock risk but does not guarantee that deadlocks are impossible.

## 9. Baseline restoration and verification

Verified the original expense row:

| expense_id | amount | description | status |
|---:|---:|---|---|
| 3 | 5000.00 | Hotel accommodation | submitted |

Verified database totals:

| expense_count | total_amount |
|---:|---:|
| 42 | 286000.00 |

The original description, amount and status were preserved. The baseline dataset remains unchanged.

# Question 36 — Least privilege roles

Create trainee_reader and trainee_writer group roles as an authorized database owner, grant database CONNECT and schema USAGE, then grant reader SELECT and writer SELECT/INSERT/UPDATE/DELETE on business tables only. Give only necessary generated-key sequence privileges if your key strategy requires them. Use SET ROLE to verify allowed and denied operations.

**Submit:** 04_roles.sql and a permission matrix; do not grant ownership or superuser.

## 1. Role creation

Created two group roles as the authorized database owner:

```sql
CREATE ROLE trainee_reader NOLOGIN;
CREATE ROLE trainee_writer NOLOGIN;
```

Both roles are non-login roles. Neither has superuser, database-creation or role-creation privileges.

## 2. Database and schema privileges

```sql
GRANT CONNECT ON DATABASE org_expenses
TO trainee_reader, trainee_writer;

GRANT USAGE ON SCHEMA org
TO trainee_reader, trainee_writer;
```

Both roles can connect to the database and access objects in the `org` schema. Neither has schema CREATE permission.

## 3. Business-table privileges

```sql
GRANT SELECT ON
    org.departments,
    org.employees,
    org.employee_profiles,
    org.categories,
    org.projects,
    org.employee_projects,
    org.expenses
TO trainee_reader;

GRANT SELECT, INSERT, UPDATE, DELETE ON
    org.departments,
    org.employees,
    org.employee_profiles,
    org.categories,
    org.projects,
    org.employee_projects,
    org.expenses
TO trainee_writer;
```

The reader role has read-only access. The writer role can perform the four specified data operations on the business tables.

## 4. Generated-key sequence privileges

The relevant primary-key columns use PostgreSQL identity columns. Ordinary inserts that allow PostgreSQL to generate identity values do not require a separate sequence privilege grant. Therefore, no unnecessary sequence privileges were granted.

## 5. SET ROLE verification

The roles were granted to the `postgres` login role for testing:

```sql
GRANT trainee_reader, trainee_writer TO postgres;
```

### Reader — allowed SELECT

```sql
SET ROLE trainee_reader;

SELECT current_user, session_user;

SELECT COUNT(*) AS employee_count
FROM org.employees;
```

Observed:
- `current_user`: `trainee_reader`
- `session_user`: `postgres`
- Employee count: `12`

### Reader — denied UPDATE

```sql
UPDATE org.expenses
SET description = description
WHERE expense_id = 3;
```

Observed: PostgreSQL rejected the operation with `permission denied for table expenses` (SQLSTATE `42501`). This confirms that the reader cannot update expenses.

### Writer — allowed INSERT

```sql
RESET ROLE;
SET ROLE trainee_writer;

INSERT INTO org.expenses (
    employee_id,
    category_id,
    amount,
    occurred_on,
    description,
    status
)
VALUES (
    101,
    1,
    123.45,
    DATE '2026-09-30',
    'Q36 disposable role test',
    'draft'
)
RETURNING expense_id, employee_id, amount, description, status;
```

Observed returned expense ID: `54`; amount: `123.45`; status: `draft`.

### Writer — allowed UPDATE

```sql
UPDATE org.expenses
SET description = 'Q36 writer update verified'
WHERE expense_id = 54
RETURNING expense_id, description, status;
```

Observed: expense ID `54` was updated successfully.

### Writer — allowed DELETE

```sql
DELETE FROM org.expenses
WHERE expense_id = 54
RETURNING expense_id, description, status;
```

Observed: expense ID `54` was returned and deleted successfully.

The disposable record was subsequently verified as absent.

## 6. Permission matrix

The following matrix was verified using PostgreSQL's privilege-checking functions:

```sql
SELECT
    r.rolname,
    has_database_privilege(
        r.rolname, 'org_expenses', 'CONNECT'
    ) AS can_connect,
    has_schema_privilege(
        r.rolname, 'org', 'USAGE'
    ) AS can_use_schema,
    has_schema_privilege(
        r.rolname, 'org', 'CREATE'
    ) AS can_create_in_schema,
    has_table_privilege(
        r.rolname, 'org.expenses', 'SELECT'
    ) AS can_select,
    has_table_privilege(
        r.rolname, 'org.expenses', 'INSERT'
    ) AS can_insert,
    has_table_privilege(
        r.rolname, 'org.expenses', 'UPDATE'
    ) AS can_update,
    has_table_privilege(
        r.rolname, 'org.expenses', 'DELETE'
    ) AS can_delete
FROM pg_roles AS r
WHERE r.rolname IN ('trainee_reader', 'trainee_writer')
ORDER BY r.rolname;
```

**Actual verification results:**

| Permission | trainee_reader | trainee_writer |
|---|---:|---:|
| Database CONNECT | Yes | Yes |
| Schema USAGE | Yes | Yes |
| Schema CREATE | No | No |
| Expense SELECT | Yes | Yes |
| Expense INSERT | No | Yes |
| Expense UPDATE | No | Yes |
| Expense DELETE | No | Yes |
| Superuser | No | No |
| Create database | No | No |
| Create roles | No | No |
| Login | No | No |

## 7. Final database verification

After testing, the disposable record was absent and the original expense data was preserved.

| Verification | Actual result |
|---|---:|
| Expense count | 42 |
| Total expense amount | 286000.00 |
| Disposable expense ID 54 | Absent |

Both roles remain non-login group roles without ownership or superuser privileges.

# Question 37 — Revoke access

Temporarily revoke writer DELETE on expenses and verify denial, then restore it. Explain why table privileges, schema USAGE and database CONNECT are separate, and why grants can still arrive through role membership or PUBLIC.

**Submit:** GRANT/REVOKE transcript and explanation using isolated test roles.

## 1. Initial privilege verification

```sql
SELECT
    has_table_privilege(
        'trainee_writer',
        'org.expenses',
        'DELETE'
    ) AS writer_can_delete;
```

Actual result: `true`.

## 2. Revoke DELETE privilege

```sql
REVOKE DELETE
ON TABLE org.expenses
FROM trainee_writer;
```

Actual result: `REVOKE`.

## 3. Verify revocation

```sql
SELECT
    has_table_privilege(
        'trainee_writer',
        'org.expenses',
        'DELETE'
    ) AS writer_can_delete;
```

Actual result: `false`.

## 4. Verify denied operation using SET ROLE

```sql
SET ROLE trainee_writer;

DELETE FROM org.expenses
WHERE expense_id = -1;
```

Actual PostgreSQL error:

```text
ERROR: permission denied for table expenses
SQL state: 42501
```

The statement was rejected because `trainee_writer` did not have DELETE permission. No business record was deleted.

## 5. Restore DELETE privilege

```sql
RESET ROLE;

GRANT DELETE
ON TABLE org.expenses
TO trainee_writer;
```

Actual results:
- `RESET`
- `GRANT`

## 6. Verify restored privilege

```sql
SELECT
    has_table_privilege(
        'trainee_writer',
        'org.expenses',
        'DELETE'
    ) AS writer_can_delete;
```

Actual result: `true`.

## 7. Verify separate privilege levels

```sql
SELECT
    has_database_privilege(
        'trainee_writer', 'org_expenses', 'CONNECT'
    ) AS database_connect,
    has_schema_privilege(
        'trainee_writer', 'org', 'USAGE'
    ) AS schema_usage,
    has_schema_privilege(
        'trainee_writer', 'org', 'CREATE'
    ) AS schema_create,
    has_table_privilege(
        'trainee_writer', 'org.expenses', 'SELECT'
    ) AS table_select,
    has_table_privilege(
        'trainee_writer', 'org.expenses', 'INSERT'
    ) AS table_insert,
    has_table_privilege(
        'trainee_writer', 'org.expenses', 'UPDATE'
    ) AS table_update,
    has_table_privilege(
        'trainee_writer', 'org.expenses', 'DELETE'
    ) AS table_delete;
```

Actual result:

| Privilege | Result |
|---|---|
| Database CONNECT | true |
| Schema USAGE | true |
| Schema CREATE | false |
| Table SELECT | true |
| Table INSERT | true |
| Table UPDATE | true |
| Table DELETE | true |

## 8. Explanation

**Database CONNECT:** This privilege permits a role to establish a connection to a particular database. It does not automatically allow access to tables.

**Schema USAGE:** This privilege allows a role to access objects within a schema, provided the role also has the required privileges on those objects. It does not grant permission to create tables or other objects.

**Table privileges:** These control operations on individual tables. SELECT permits reading, INSERT permits adding rows, UPDATE permits modifying rows, and DELETE permits removing rows.

These permissions are separate because PostgreSQL checks access at different levels. A role may have database CONNECT and schema USAGE but still be unable to read or modify a table without the appropriate table privilege.

**Role membership:** A user can receive privileges through membership in another role. Therefore, revoking a direct table grant may not remove access if the user inherits the same privilege from a granted role.

**PUBLIC:** PostgreSQL's PUBLIC role represents all database roles. If a privilege is granted to PUBLIC, revoking it from one individual role does not remove the PUBLIC grant. Access must be checked across all applicable grant paths.

# Question 38 — Choose Indexes

List indexes already created for primary and unique keys. Decide whether to add expenses(employee_id, occurred_on), a partial index for submitted expenses, and an expression index for a case-normalized lookup. Explain selectivity, leading columns and write overhead; avoid redundant indexes.

**Submit:** 05_indexes.sql and workload-based justification for each choice.

## 1. Existing primary-key and unique-key indexes

The existing database contains the following 13 indexes:

| Table | Index | Indexed column(s) | Purpose |
|---|---|---|---|
| categories | categories_pkey | category_id | Primary key |
| categories | categories_name_key | name | Unique constraint |
| departments | departments_pkey | department_id | Primary key |
| departments | departments_name_key | name | Unique constraint |
| employee_profiles | employee_profiles_pkey | employee_id | Primary key |
| employee_projects | pk_employee_projects | employee_id, project_id | Composite primary key |
| employees | employees_pkey | employee_id | Primary key |
| employees | employees_employee_code_key | employee_code | Unique constraint |
| employees | idx_employees_email_lower | LOWER(email) | Unique expression index |
| expense_audit | expense_audit_pkey | audit_id | Primary key |
| expenses | expenses_pkey | expense_id | Primary key |
| projects | projects_pkey | project_id | Primary key |
| projects | projects_name_key | name | Unique constraint |

PostgreSQL automatically creates indexes to enforce primary-key and unique constraints. The existing `idx_employees_email_lower` is a unique expression index that supports case-normalized email lookups.

## 2. Index selection and workload justification

### A. Composite employee and date index

**Decision: Create.**

```sql
CREATE INDEX idx_expenses_employee_date
ON org.expenses (employee_id, occurred_on);
```

**Workload:** Retrieve an employee's expenses within a specified date range.

```sql
SELECT
    expense_id,
    employee_id,
    occurred_on,
    amount,
    status
FROM org.expenses
WHERE employee_id = 101
  AND occurred_on >= DATE '2026-07-01'
  AND occurred_on < DATE '2026-10-01'
ORDER BY occurred_on;
```

**Justification:**
- `employee_id` is the leading column because the workload first identifies an employee.
- `occurred_on` supports the date-range condition after the employee lookup.
- The composite index is useful for queries filtering by both columns and can also support queries filtering by `employee_id` alone.
- Its selectivity depends on how many expense records belong to each employee and how narrow the requested date range is.

### B. Partial index for submitted expenses

**Decision: Create.**

```sql
CREATE INDEX idx_expenses_submitted_date
ON org.expenses (occurred_on)
WHERE status = 'submitted';
```

**Workload:** Retrieve submitted expenses within a reporting period.

```sql
SELECT
    expense_id,
    employee_id,
    occurred_on,
    amount
FROM org.expenses
WHERE status = 'submitted'
  AND occurred_on >= DATE '2026-07-01'
  AND occurred_on < DATE '2026-10-01'
ORDER BY occurred_on;
```

**Justification:**
- The index contains only rows whose status is `submitted`.
- It is smaller than a full-table index on `occurred_on` when submitted expenses are a subset of all expenses.
- The date column supports date-range searches within that subset.
- PostgreSQL can use this index when the query condition implies the partial-index predicate.
- It is useful when submitted-expense reporting is a recurring workload.

### C. Expression index for case-normalized lookup

**Decision: Do not create another index.**

The database already contains:

```sql
CREATE UNIQUE INDEX idx_employees_email_lower
ON org.employees (LOWER(email));
```

Example lookup:

```sql
SELECT
    employee_id,
    full_name,
    email
FROM org.employees
WHERE LOWER(email) = LOWER('RAHUL@EXAMPLE.COM');
```

**Justification:**
- The expression index supports lookups using `LOWER(email)`.
- It provides case-normalized matching.
- Its unique property also prevents duplicate email values when compared in lowercase.
- Creating another index on the same expression would be redundant and would increase storage and write overhead.

## 3. Selectivity, leading columns and write overhead

**Selectivity:** Selectivity describes how effectively an index narrows a search to a smaller subset of rows. A highly selective condition identifies relatively few rows and may make an index scan beneficial. A condition matching many rows may make a sequential scan more efficient.

**Leading columns:** In a composite B-tree index, the leftmost column is especially important. The `(employee_id, occurred_on)` index supports employee-based searches and employee-plus-date searches. It is not designed to efficiently replace a date-only index for arbitrary date searches.

**Write overhead:** Indexes require storage and maintenance. INSERT, DELETE and relevant UPDATE operations must maintain affected indexes. Additional indexes can therefore increase write costs, so indexes should be justified by actual query workloads rather than added indiscriminately.

## 4. Final index script — 05_indexes.sql

```sql
-- Q38: Choose indexes
-- Schema: org
-- Database: org_expenses

-- Existing primary-key and unique indexes are created
-- automatically by their constraints.
-- The expression index on LOWER(employees.email)
-- already exists; do not create a duplicate.

-- Composite index for employee-specific date-range searches.
CREATE INDEX idx_expenses_employee_date
ON org.expenses (employee_id, occurred_on);

-- Partial index for submitted-expense date-range searches.
CREATE INDEX idx_expenses_submitted_date
ON org.expenses (occurred_on)
WHERE status = 'submitted';
```

## 5. Verification evidence

The database returned the following three expense indexes after execution:

| Index | Definition |
|---|---|
| expenses_pkey | UNIQUE B-tree (expense_id) |
| idx_expenses_employee_date | B-tree (employee_id, occurred_on) |
| idx_expenses_submitted_date | B-tree (occurred_on) WHERE status = 'submitted' |

The two new indexes were created successfully. The verification query confirmed that both were present alongside the original primary-key index.

The database now has 15 indexes in the `org` schema: 13 original indexes and 2 additional workload-based indexes.

# Question

**39 Measure a query plan**

In a disposable performance database, generate at least 50000 valid expenses using SQL generate_series, retaining the same schema rules. Run ANALYZE; capture EXPLAIN (ANALYZE, BUFFERS) for a selective employee/date query before and after the relevant index. Explain scan type, row estimates and why an index need not be selected or faster.

**Submit Plans, row count, repeated observations and an honest conclusion; keep performance data separate from baseline reports.**

---

# Q39 — Query Plan Measurement

## 1. Performance database and dataset

The experiment was conducted in the separate `org_expenses_performance` database, using `org.performance_expenses`.

The performance table contains **50,000 rows**, generated using `generate_series`.

The table structure used for the experiment:

| Column | Data type | Nullable |
|---|---|---|
| expense_id | bigint | No |
| employee_id | integer | No |
| category_id | integer | No |
| amount | numeric | No |
| occurred_on | date | No |
| status | character varying | No |

Dataset distribution:

- 500 employees.
- 100 expenses per employee.
- 50,000 expenses in total.
- Date range: 2025-01-01 to 2026-12-31.

The performance data remains separate from the baseline business database.

## 2. Existing indexes before the experiment

The initial indexes were:

| Index | Indexed column |
|---|---|
| `performance_expenses_pkey` | `expense_id` |
| `idx_performance_employee` | `employee_id` |
| `idx_performance_date` | `occurred_on` |

The table statistics were refreshed using:

```sql
ANALYZE org.performance_expenses;
```

## 3. Selective employee/date query

The same query was executed before and after creating the composite index.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    expense_id,
    employee_id,
    occurred_on,
    amount,
    status
FROM org.performance_expenses
WHERE employee_id = 250
  AND occurred_on >= DATE '2026-06-01'
  AND occurred_on < DATE '2026-07-01'
ORDER BY occurred_on;
```

The query filters by one employee and a one-month date range.

## 4. Execution plan before the composite index

The original plan used the two separate indexes.

Simplified plan structure:

```text
Sort
  Sort Key: occurred_on
  -> Bitmap Heap Scan
       -> BitmapAnd
            -> Bitmap Index Scan
                 idx_performance_employee
            -> Bitmap Index Scan
                 idx_performance_date
```

Observed measurements:

| Measurement | Result |
|---|---:|
| Estimated rows | 4 |
| Actual rows | 5 |
| Employee index rows | 100 |
| Date index rows | 2,040 |
| Heap blocks | 5 |
| Shared buffer hits | 8 |
| Shared buffer reads | 3 |
| Planning time | 0.350 ms |
| Execution time | 2.142 ms |

**Explanation:** PostgreSQL used each individual index to identify matching row locations. The `BitmapAnd` operation combined the two sets of locations. A `Bitmap Heap Scan` then retrieved the matching table rows, followed by a sort on `occurred_on`.

## 5. Create the composite index

The composite index combines the equality filter and date range columns.

```sql
CREATE INDEX idx_performance_employee_date
ON org.performance_expenses (employee_id, occurred_on);
```

Statistics were refreshed:

```sql
ANALYZE org.performance_expenses;
```

The composite index definition was verified:

```sql
CREATE INDEX idx_performance_employee_date
ON org.performance_expenses USING btree
(employee_id, occurred_on);
```

## 6. Execution plan after the composite index

The new plan used the composite index directly.

Simplified plan structure:

```text
Sort
  Sort Key: occurred_on
  -> Bitmap Heap Scan
       -> Bitmap Index Scan
            idx_performance_employee_date
```

Initial after-index measurements:

| Measurement | Result |
|---|---:|
| Estimated rows | 4 |
| Actual rows | 5 |
| Heap blocks | 5 |
| Shared buffer hits | 5 |
| Shared buffer reads | 2 |
| Planning time | 0.440 ms |
| Execution time | 0.171 ms |

**Explanation:** The composite index supported both conditions in one index scan. PostgreSQL no longer needed to combine two separate bitmap index scans with `BitmapAnd`.

The plan still used a bitmap heap scan and a sort. A bitmap heap scan does not guarantee rows will be returned in index order, so the sort remained necessary.

## 7. Repeated execution observations

The same query was executed three additional times without changing the query, data or indexes.

| Measurement | Execution time |
|---|---:|
| Initial after-index run | 0.171 ms |
| Repeat 1 | 0.138 ms |
| Repeat 2 | 0.095 ms |
| Repeat 3 | 0.120 ms |
| Average of three repeats | 0.118 ms |

All three repeated plans continued to use `idx_performance_employee_date` and returned five rows.

The repeated measurements varied. Buffer activity also changed: the repeat runs reported seven shared buffer hits, consistent with the table pages being cached during subsequent executions.

## 8. Comparison and interpretation

| Metric | Before index | After index — initial |
|---|---:|---:|
| Index strategy | Two separate indexes combined with BitmapAnd | One composite index |
| Estimated rows | 4 | 4 |
| Actual rows | 5 | 5 |
| Heap blocks | 5 | 5 |
| Execution time | 2.142 ms | 0.171 ms |

The initial measured execution time decreased by approximately 92% in this experiment.

The planner estimated four rows in both plans, while the query actually returned five. This indicates a small difference between estimated and actual cardinality.

The composite index reduced the work needed to identify matching row locations. However, the measured timing is specific to this dataset, query and database environment. It should not be treated as a guaranteed improvement for every workload.

## 9. Why an index might not be selected or faster

PostgreSQL's query planner compares estimated costs and chooses the plan it expects to be most efficient.

An index might not be selected when:

- A query returns a large proportion of the table, making a sequential scan cheaper.
- A table is small enough that scanning it is inexpensive.
- The filter conditions are not selective.
- The indexed columns do not match the query predicates effectively.
- Statistics are outdated or do not represent the data distribution accurately.

An index might also fail to improve execution time when:

- Disk or memory caching already makes table access inexpensive.
- Fetching many scattered rows requires substantial heap access.
- Index maintenance adds write overhead to INSERT, UPDATE and DELETE operations.
- Sorting, joins or other operations dominate the query cost.
- The measured query is too small for timing differences to be consistently meaningful.

The composite index has `employee_id` as its leading column, followed by `occurred_on`. This ordering is suitable for the tested equality condition on employee and date-range condition on the same employee.

The experiment demonstrates why index selection should be based on actual query plans and workload measurements rather than creating indexes indiscriminately.

# Question

**40 Foreign keys and integrity**

Explain why PostgreSQL creates indexes for primary/unique constraints but does not automatically index referencing foreign-key columns. Demonstrate a restricted parent deletion and a chosen cascade only on a disposable profile or junction relation. Discuss the integrity versus performance roles of constraints and indexes.

**Submit Catalog query, rejected parent delete and controlled referential-action example.**

---

# Q40 — Foreign Keys and Integrity

## 1. Why primary and unique constraints create indexes

PostgreSQL automatically creates unique B-tree indexes to enforce primary-key and unique constraints.

These indexes ensure that:
- A primary-key value is unique and not NULL.
- A unique-constrained value cannot be duplicated.
- PostgreSQL can efficiently locate referenced parent rows when checking foreign-key relationships.

A foreign-key constraint on a referencing column does not automatically create an index on that column.

The reason is that foreign-key columns can have different workload requirements. Automatically indexing every foreign key would increase storage consumption and add overhead to INSERT, UPDATE and DELETE operations.

A referencing-column index can improve:
- Joins between parent and child tables.
- Searches and filtering by foreign-key values.
- Parent DELETE or referenced-key UPDATE checks, because PostgreSQL must locate referencing rows.

Therefore, foreign-key indexes should be selected according to actual query and deletion workloads.

## 2. Catalog query — foreign-key constraints

The following query identifies the referencing table, referenced table, delete action and constraint definition.

```sql
SELECT
    con.conname AS constraint_name,
    con.conrelid::regclass AS referencing_table,
    con.confrelid::regclass AS referenced_table,
    CASE con.confdeltype
        WHEN 'a' THEN 'NO ACTION'
        WHEN 'r' THEN 'RESTRICT'
        WHEN 'c' THEN 'CASCADE'
        WHEN 'n' THEN 'SET NULL'
        WHEN 'd' THEN 'SET DEFAULT'
    END AS on_delete_action,
    pg_get_constraintdef(con.oid) AS constraint_definition
FROM pg_constraint AS con
WHERE con.contype = 'f'
  AND con.connamespace = 'org'::regnamespace
ORDER BY referencing_table, constraint_name;
```

### Verified catalog output

| Foreign-key constraint | Referencing table | Referenced table | ON DELETE |
|---|---|---|---|
| `fk_employee_department` | employees | departments | RESTRICT |
| `fk_employee_manager` | employees | employees | SET NULL |
| `fk_profile_employee` | employee_profiles | employees | CASCADE |
| `fk_project_department` | projects | departments | RESTRICT |
| `fk_assignment_employee` | employee_projects | employees | CASCADE |
| `fk_assignment_project` | employee_projects | projects | CASCADE |
| `fk_expense_category` | expenses | categories | RESTRICT |
| `fk_expense_employee` | expenses | employees | RESTRICT |

## 3. Demonstrate restricted parent deletion

Employee `101` was referenced by existing expense records.

The following transaction attempted to delete that employee:

```sql
BEGIN;

SAVEPOINT before_restricted_delete;

DELETE FROM org.employees
WHERE employee_id = 101;
```

### Actual PostgreSQL error

```text
ERROR: update or delete on table "employees"
violates RESTRICT setting of foreign key constraint
"fk_expense_employee" on table "expenses"

Key (employee_id)=(101) is referenced from table "expenses".

SQL state: 23001
```

PostgreSQL rejected the deletion because the employee is referenced by expense records.

The transaction was recovered using:

```sql
ROLLBACK TO SAVEPOINT before_restricted_delete;

ROLLBACK;
```

This demonstrated that `ON DELETE RESTRICT` protects referenced employee records from accidental deletion.

## 4. Controlled ON DELETE CASCADE example

The existing profile relationship uses:

```sql
FOREIGN KEY (employee_id)
REFERENCES org.employees(employee_id)
ON DELETE CASCADE
```

A disposable employee was inserted:

```sql
BEGIN;

INSERT INTO org.employees (
    employee_code,
    full_name,
    email,
    department_id,
    manager_id,
    hired_on,
    is_active
)
VALUES (
    'Q40-CASCADE-TEST',
    'Q40 Cascade Test',
    'q40.cascade.test@example.com',
    1,
    NULL,
    DATE '2026-12-20',
    TRUE
)
RETURNING employee_id;
```

Returned employee ID: **113**.

A matching disposable profile was inserted:

```sql
INSERT INTO org.employee_profiles (
    employee_id,
    phone,
    address
)
VALUES (
    113,
    '9000000040',
    'Q40 Cascade Test Address'
)
RETURNING *;
```

The employee and profile were verified using:

```sql
SELECT
    e.employee_id,
    e.full_name,
    ep.phone,
    ep.address
FROM org.employees AS e
JOIN org.employee_profiles AS ep
    ON ep.employee_id = e.employee_id
WHERE e.employee_id = 113;
```

The result confirmed that both records existed.

### Delete the disposable parent

```sql
DELETE FROM org.employees
WHERE employee_id = 113
RETURNING employee_id, full_name;
```

The employee and profile were then checked:

```sql
SELECT
    EXISTS (
        SELECT 1 FROM org.employees
        WHERE employee_id = 113
    ) AS employee_exists,
    EXISTS (
        SELECT 1 FROM org.employee_profiles
        WHERE employee_id = 113
    ) AS profile_exists;
```

Actual result:

| employee_exists | profile_exists |
|---|---|
| false | false |

This proves that deleting the parent employee automatically deleted its associated profile through `ON DELETE CASCADE`.

### Rollback and restoration

The transaction was rolled back:

```sql
ROLLBACK;
```

Because the disposable employee and profile had been inserted within the same uncommitted transaction, rollback removed the temporary experiment and restored the original database state.

## 5. Final baseline verification

The following query checked the database after the experiment:

```sql
SELECT
    (SELECT COUNT(*) FROM org.employees) AS employee_count,
    (SELECT COUNT(*) FROM org.employee_profiles) AS profile_count,
    (SELECT COUNT(*) FROM org.expenses) AS expense_count,
    (SELECT SUM(amount) FROM org.expenses) AS total_amount;
```

Actual output:

| Employee count | Profile count | Expense count | Total amount |
|---:|---:|---:|---:|
| 12 | 6 | 42 | 286000.00 |

The baseline data was preserved.

## 6. Integrity versus performance: constraints and indexes

| Feature | Constraint | Index |
|---|---|---|
| Primary key uniqueness | Enforces it | Supports efficient lookup |
| Foreign-key integrity | Prevents orphan references | Can speed up referencing-row searches |
| Unique values | Enforces uniqueness | Supports efficient searches |
| Query performance | Not its primary purpose | Improves suitable query access |
| Write overhead | Validation cost | Maintenance cost during data changes |

**Foreign-key constraints protect data integrity.** They ensure that referencing values correspond to valid parent records and apply the configured referential action.

**Indexes improve performance.** They help PostgreSQL locate rows efficiently, but an index alone does not guarantee referential integrity.

An index should be justified by the application's workload, including joins, filters, updates and deletes. Constraints should be designed to protect the correctness of the data regardless of whether an additional index is created.

# Question

**41 User defined function**

Create a scalar SQL or PL/pgSQL function org.expense_band(NUMERIC) returning the Q20 bands. Define handling for NULL and invalid nonpositive inputs. Compare calling it in SELECT with using a built-in scalar function and with using a procedure.

**Submit 06_programmability.sql function definition and boundary/NULL checks.**

---

# Q41 — User Defined Function

## 1. Function definition

The function `org.expense_band(NUMERIC)` classifies positive expense amounts into three bands using the Q20 boundaries.

```sql
CREATE OR REPLACE FUNCTION org.expense_band(p_amount NUMERIC)
RETURNS VARCHAR
LANGUAGE plpgsql
IMMUTABLE
AS $$
BEGIN
    IF p_amount IS NULL THEN
        RETURN NULL;
    END IF;

    IF p_amount <= 0 THEN
        RAISE EXCEPTION
            'Expense amount must be greater than zero. Received: %',
            p_amount;
    END IF;

    RETURN CASE
        WHEN p_amount <= 5000 THEN 'small'
        WHEN p_amount <= 15000 THEN 'medium'
        ELSE 'large'
    END;
END;
$$;
```

### Function behavior

| Input | Result |
|---:|---|
| NULL | NULL |
| Zero or negative | Raises an exception |
| Greater than 0 through 5,000 | small |
| Greater than 5,000 through 15,000 | medium |
| Greater than 15,000 | large |

The function is marked `IMMUTABLE` because its result depends only on its input and does not read or modify database state.

## 2. Boundary-value verification

The following query tested the classification boundaries:

```sql
SELECT
    test.amount,
    org.expense_band(test.amount) AS expense_band
FROM (
    VALUES
        (0.01::NUMERIC),
        (5000::NUMERIC),
        (5000.01::NUMERIC),
        (10000::NUMERIC),
        (15000::NUMERIC),
        (15000.01::NUMERIC),
        (NULL::NUMERIC)
) AS test(amount);
```

### Actual positive-value results

| Amount | Expected band | Actual band |
|---:|---|---|
| 0.01 | small | small |
| 5000.00 | small | small |
| 5000.01 | medium | medium |
| 10000.00 | medium | medium |
| 15000.00 | medium | medium |
| 15000.01 | large | large |

All six positive boundary tests passed.

## 3. NULL verification

Test:

```sql
SELECT
    org.expense_band(NULL::NUMERIC) IS NULL
    AS null_input_returns_null;
```

Actual result:

```text
true
```

The function explicitly returns NULL for a NULL input.

## 4. Invalid-input verification

Zero test:

```sql
SELECT org.expense_band(0::NUMERIC);
```

Negative-value test:

```sql
SELECT org.expense_band(-100::NUMERIC);
```

Both tests raised the expected exception:

```text
ERROR: Expense amount must be greater than zero.
SQL state: P0001
```

This prevents zero and negative values from being classified as valid expense bands.

## 5. Calling the function with a built-in scalar function

The following query applies the user-defined function and PostgreSQL's built-in `ROUND` function to the same expense rows:

```sql
SELECT
    amount,
    org.expense_band(amount) AS user_defined_band,
    ROUND(amount, 0) AS built_in_round
FROM org.expenses
ORDER BY expense_id
LIMIT 5;
```

### Actual output

| Amount | User-defined band | Built-in ROUND |
|---:|---|---:|
| 15000.00 | medium | 15000 |
| 1200.00 | small | 1200 |
| 5000.00 | small | 5000 |
| 21200.00 | large | 21200 |
| 3000.00 | small | 3000 |

Both functions are scalar functions. They return one value for each input row and can be used in a `SELECT` expression.

## 6. Function versus built-in function versus procedure

| Feature | User-defined scalar function | Built-in scalar function | Stored procedure |
|---|---|---|---|
| Purpose | Implements custom business logic | Provides predefined database operations | Performs database operations or workflows |
| Invocation | `SELECT` | `SELECT` | `CALL` |
| Returns scalar value | Yes | Yes | Not as a scalar expression |
| Example | `org.expense_band(amount)` | `ROUND(amount, 0)` | `CALL org.submit_expense(1)` |
| Typical use | Custom calculations and classifications | Rounding, string and date operations | Multi-step business operations |

A scalar function returns a value and can be embedded in SQL expressions. A built-in scalar function is supplied by PostgreSQL, whereas a user-defined function is created by the database developer.

A procedure is invoked with `CALL` and is used to perform operations or workflows. It is not used as a scalar expression inside a `SELECT` statement.

## 7. Final verification

The final function definition was retrieved successfully using:

```sql
SELECT pg_get_functiondef(
    'org.expense_band(numeric)'::regprocedure
);
```

The verified definition has:
- Function name: `org.expense_band`
- Parameter: `p_amount NUMERIC`
- Return type: `character varying`
- Language: `plpgsql`
- Volatility: `IMMUTABLE`

The function definition and all required boundary, NULL and invalid-input checks were verified.

# Question 42 — Audit Trigger

**Question**

42 Audit trigger

Create expense_audit and an AFTER INSERT OR UPDATE OR DELETE row trigger on expenses. Use a function returning trigger with OLD/NEW snapshots, timestamp and actor. Protect audit writes with a narrowly scoped owner-controlled SECURITY DEFINER function, safe search_path and schema-qualified objects; deny writer direct audit mutation and schema CREATE. Explain why an audit foreign key to a deleted expense would be unsuitable.

**Submit:** Definitions, three audited operations as trainee_writer, denied direct audit edits and rollback.

## 1. Definitions

### Audit table

The existing `org.expense_audit` table was retained and extended with a separate `definer_role` column.

Its structure is:

| Column | Data type | Purpose |
|---|---|---|
| audit_id | BIGINT | Identity primary key |
| expense_id | INTEGER | Historical expense identifier; no foreign key |
| operation | VARCHAR | INSERT, UPDATE or DELETE |
| old_data | JSONB | Previous row snapshot |
| new_data | JSONB | New row snapshot |
| changed_at | TIMESTAMPTZ | Audit timestamp |
| changed_by | TEXT | Invoking role |
| definer_role | TEXT | SECURITY DEFINER function owner |

The additional column was created using:

```sql
ALTER TABLE org.expense_audit
ADD COLUMN definer_role TEXT;
```

### Trigger function

The function is owned by `postgres`, uses `SECURITY DEFINER`, and restricts its search path to `pg_catalog`.

```sql
CREATE OR REPLACE FUNCTION org.log_expense_changes()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog
AS $function$
DECLARE
    v_actor TEXT;
    v_definer TEXT;
BEGIN
    v_actor := NULLIF(current_setting('role', true), 'none');

    IF v_actor IS NULL THEN
        v_actor := session_user;
    END IF;

    v_definer := current_user;

    IF TG_OP = 'INSERT' THEN
        INSERT INTO org.expense_audit (
            expense_id, operation, changed_by,
            definer_role, old_data, new_data
        )
        VALUES (
            NEW.expense_id, 'INSERT', v_actor,
            v_definer, NULL, to_jsonb(NEW)
        );

        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO org.expense_audit (
            expense_id, operation, changed_by,
            definer_role, old_data, new_data
        )
        VALUES (
            NEW.expense_id, 'UPDATE', v_actor,
            v_definer, to_jsonb(OLD), to_jsonb(NEW)
        );

        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO org.expense_audit (
            expense_id, operation, changed_by,
            definer_role, old_data, new_data
        )
        VALUES (
            OLD.expense_id, 'DELETE', v_actor,
            v_definer, to_jsonb(OLD), NULL
        );

        RETURN OLD;
    END IF;

    RETURN NULL;
END;
$function$;
```

### AFTER row triggers

The three existing triggers were retained:

```sql
CREATE TRIGGER trg_expense_audit_insert
AFTER INSERT ON org.expenses
FOR EACH ROW
EXECUTE FUNCTION org.log_expense_changes();

CREATE TRIGGER trg_expense_audit_update
AFTER UPDATE ON org.expenses
FOR EACH ROW
EXECUTE FUNCTION org.log_expense_changes();

CREATE TRIGGER trg_expense_audit_delete
AFTER DELETE ON org.expenses
FOR EACH ROW
EXECUTE FUNCTION org.log_expense_changes();
```

### Security restrictions

```sql
REVOKE ALL ON FUNCTION org.log_expense_changes()
FROM PUBLIC;

REVOKE ALL ON FUNCTION org.log_expense_changes()
FROM trainee_writer;

REVOKE INSERT, UPDATE, DELETE
ON TABLE org.expense_audit
FROM trainee_writer;
```

The writer also has no CREATE privilege on schema `org`.

## 2. Security verification

| Permission | Result |
|---|---|
| Writer SELECT audit | FALSE |
| Writer INSERT audit | FALSE |
| Writer UPDATE audit | FALSE |
| Writer DELETE audit | FALSE |
| Writer EXECUTE trigger function | FALSE |
| Writer CREATE in schema org | FALSE |

The function security verification returned:

- Owner: `postgres`
- SECURITY DEFINER: `true`
- Search path: `pg_catalog`

## 3. Three audited operations as trainee_writer

A disposable expense was inserted using `SET LOCAL ROLE trainee_writer`.

**Test expense ID:** 55

| Operation | Amount | Result |
|---|---:|---|
| INSERT | 123.45 | Successful |
| UPDATE | 234.56 | Successful |
| DELETE | 234.56 | Successful |

All three operations automatically generated audit records.

### Audit record verification

| Audit ID | Operation | changed_by | definer_role |
|---:|---|---|---|
| 25 | INSERT | trainee_writer | postgres |
| 26 | UPDATE | trainee_writer | postgres |
| 27 | DELETE | trainee_writer | postgres |

Snapshot verification:

- INSERT: `old_data` was NULL and `new_data` contained the inserted row.
- UPDATE: `old_data` contained the previous values and `new_data` contained the updated values.
- DELETE: `old_data` contained the deleted row and `new_data` was NULL.

The timestamps were recorded automatically.

## 4. Denied direct audit edits

The following operations were attempted as `trainee_writer`:

| Attempt | PostgreSQL result |
|---|---|
| Direct INSERT | Denied — SQLSTATE 42501 |
| Direct UPDATE | Denied — SQLSTATE 42501 |
| Direct DELETE | Denied — SQLSTATE 42501 |

All three operations returned:

`ERROR: permission denied for table expense_audit`

This confirms that the writer cannot modify audit records directly, while the owner-controlled trigger function can insert audit records automatically.

## 5. Rollback verification

The test transaction was rolled back:

```sql
ROLLBACK;
```

The following verification query was executed:

```sql
SELECT
    EXISTS (
        SELECT 1
        FROM org.expenses
        WHERE expense_id = 55
    ) AS test_expense_exists,
    EXISTS (
        SELECT 1
        FROM org.expense_audit
        WHERE expense_id = 55
    ) AS test_audit_exists;
```

Actual result:

| test_expense_exists | test_audit_exists |
|---|---|
| FALSE | FALSE |

The disposable expense and its three audit records were removed by rollback. The original database data was preserved.

## 6. Why the audit table should not have a foreign key to expenses

An audit record must preserve historical information even after its original expense is deleted.

A foreign key using `ON DELETE RESTRICT` would prevent deleting an expense while its audit records exist. A foreign key using `ON DELETE CASCADE` would delete the audit history along with the expense.

Neither behaviour is appropriate for a historical audit table.

Therefore, `expense_id` is retained as a historical identifier without a foreign key to `org.expenses`. The JSONB snapshots preserve the previous and new expense data independently.

## 7. Trigger function versus procedure

A PostgreSQL trigger invokes a function that returns `TRIGGER`. It receives the trigger context through variables such as `TG_OP`, `OLD` and `NEW`.

A procedure is invoked using `CALL` and is not a trigger function. Therefore, `org.log_expense_changes()` is correctly implemented as a trigger function, not a procedure.

# Question 43 — Timestamp and protected states

## Question

43 Timestamp and protected states

Add a BEFORE UPDATE trigger to set updated_at and prevent amount/category/employee/date changes when OLD.status is approved. Allow description edits and explicit status transitions only under your documented policy. Use IS DISTINCT FROM for nullable comparisons where needed.

**Submit:** One accepted update, one rejected update, and before/after timestamp evidence.

## 1. Implementation

Two BEFORE UPDATE triggers are used on `org.expenses`:

- `trg_expense_timestamp` calls `org.update_expense_timestamp()`.
- `trg_protect_expense_state` calls `org.protect_expense_state()`.

### 1.1 Timestamp function

```sql
CREATE OR REPLACE FUNCTION org.update_expense_timestamp()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $function$
BEGIN
    NEW.updated_at := CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$function$;
```

This function automatically updates `updated_at` whenever an expense row is updated.

### 1.2 Protected-state function

The documented status-transition policy is:

| Existing status | Permitted next status |
|---|---|
| draft | draft or submitted |
| submitted | submitted, approved or rejected |
| approved | approved only |
| rejected | rejected or draft |

Additional rules:

- Approved expenses cannot have their amount, category, employee or date changed.
- Description edits are permitted, including for approved expenses.
- Rejected expenses can return to draft for correction.
- Other status transitions are rejected.

```sql
CREATE OR REPLACE FUNCTION org.protect_expense_state()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $function$
BEGIN
    -- Approved expenses: protect business fields and status.
    IF OLD.status = 'approved' THEN

        IF NEW.amount IS DISTINCT FROM OLD.amount
           OR NEW.category_id IS DISTINCT FROM OLD.category_id
           OR NEW.employee_id IS DISTINCT FROM OLD.employee_id
           OR NEW.occurred_on IS DISTINCT FROM OLD.occurred_on
           OR NEW.status IS DISTINCT FROM OLD.status
        THEN
            RAISE EXCEPTION
                'Approved expenses cannot change amount, category, employee, date or status';
        END IF;

    -- Draft transition policy.
    ELSIF OLD.status = 'draft' THEN

        IF NEW.status NOT IN ('draft', 'submitted') THEN
            RAISE EXCEPTION
                'Draft expenses can only remain draft or become submitted';
        END IF;

    -- Submitted transition policy.
    ELSIF OLD.status = 'submitted' THEN

        IF NEW.status NOT IN ('submitted', 'approved', 'rejected') THEN
            RAISE EXCEPTION
                'Submitted expenses can only remain submitted or become approved or rejected';
        END IF;

    -- Rejected transition policy.
    ELSIF OLD.status = 'rejected' THEN

        IF NEW.status NOT IN ('rejected', 'draft') THEN
            RAISE EXCEPTION
                'Rejected expenses can only remain rejected or return to draft';
        END IF;

    END IF;

    RETURN NEW;
END;
$function$;
```

`IS DISTINCT FROM` is used to compare values safely, including nullable values. Unlike ordinary inequality comparisons, it treats NULL as a comparable value.

### 1.3 Trigger definitions

```sql
CREATE TRIGGER trg_expense_timestamp
BEFORE UPDATE ON org.expenses
FOR EACH ROW
EXECUTE FUNCTION org.update_expense_timestamp();

CREATE TRIGGER trg_protect_expense_state
BEFORE UPDATE ON org.expenses
FOR EACH ROW
EXECUTE FUNCTION org.protect_expense_state();
```

Both triggers were already present in the database and were verified. The function definitions were updated without replacing the existing triggers.

## 2. Trigger verification

The following catalog query verified the BEFORE UPDATE triggers:

```sql
SELECT
    trigger_name,
    event_manipulation,
    action_timing,
    action_orientation,
    action_statement
FROM information_schema.triggers
WHERE event_object_schema = 'org'
  AND event_object_table = 'expenses'
  AND action_timing = 'BEFORE'
ORDER BY trigger_name;
```

Verified output:

| Trigger | Event | Timing | Orientation | Function |
|---|---|---|---|---|
| trg_expense_timestamp | UPDATE | BEFORE | ROW | org.update_expense_timestamp() |
| trg_protect_expense_state | UPDATE | BEFORE | ROW | org.protect_expense_state() |

## 3. Accepted update test

Expense ID 1 was an approved expense.

Before the update:

| Field | Value |
|---|---|
| expense_id | 1 |
| status | approved |
| amount | 15000.00 |
| description | Business flight |
| updated_at | NULL |

The description was changed without modifying any protected business field.

```sql
UPDATE org.expenses
SET description = 'Business flight - Q43 accepted update'
WHERE expense_id = 1
RETURNING
    expense_id,
    status,
    amount,
    description,
    updated_at;
```

Verified output:

| expense_id | status | amount | description | updated_at |
|---|---|---:|---|---|
| 1 | approved | 15000.00 | Business flight - Q43 accepted update | 2026-12-20 22:05:50.299719+05:30 |

The update succeeded. The description changed, while the approved status and amount remained unchanged. The timestamp trigger automatically populated `updated_at`.

## 4. Rejected update test

An attempt was made to change the amount of the same approved expense.

```sql
UPDATE org.expenses
SET amount = 16000.00
WHERE expense_id = 1;
```

PostgreSQL returned the expected error:

```text
ERROR: Approved expenses cannot change amount, category, employee, date or status
CONTEXT: PL/pgSQL function org.protect_expense_state() line 11 at RAISE

SQL state: P0001
```

The update was rejected by the protection trigger.

## 5. Before-and-after timestamp evidence

The original values were captured before testing:

| expense_id | status | amount | description | timestamp_before |
|---|---|---:|---|---|
| 1 | approved | 15000.00 | Business flight | NULL |
| 5 | draft | 3000.00 | Software subscription | 2026-12-20 19:01:42.7541+05:30 |

After the accepted and rejected update tests, the following values were verified:

| expense_id | status | amount | description | timestamp_after |
|---|---|---:|---|---|
| 1 | approved | 15000.00 | Business flight - Q43 accepted update | 2026-12-20 22:05:50.299719+05:30 |
| 5 | draft | 3000.00 | Software subscription | 2026-12-20 19:01:42.7541+05:30 |

The evidence confirms that:

- The accepted description update changed the timestamp.
- The rejected amount update did not change the amount.
- The approved expense retained its protected fields.
- The unrelated draft expense remained unchanged.
- The timestamp trigger and protection trigger worked together as intended.

# 44. Stored procedure

## Question

Create `org.submit_expense(expense_id)` that atomically changes only a draft expense to submitted and raises a clear error for a missing ID or any other state. Use CALL; leave transaction commit/rollback to the caller and let Q42 record the audit automatically.

**Submit:** Procedure definition and successful, repeated and missing-ID calls.

## 1. Procedure definition

```sql
CREATE OR REPLACE PROCEDURE org.submit_expense(
    IN p_expense_id INTEGER
)
LANGUAGE plpgsql
AS $procedure$
DECLARE
    v_status VARCHAR(20);
BEGIN
    -- Check whether the expense exists and lock its row.
    SELECT status
    INTO v_status
    FROM org.expenses
    WHERE expense_id = p_expense_id
    FOR UPDATE;

    IF NOT FOUND THEN
        RAISE EXCEPTION
            'Expense ID % does not exist', p_expense_id;
    END IF;

    -- Only draft expenses can be submitted.
    IF v_status <> 'draft' THEN
        RAISE EXCEPTION
            'Expense ID % cannot be submitted because its current status is %',
            p_expense_id, v_status;
    END IF;

    -- Update the expense status.
    UPDATE org.expenses
    SET status = 'submitted'
    WHERE expense_id = p_expense_id;

END;
$procedure$;
```

The procedure uses `SELECT ... FOR UPDATE` to lock the expense row while checking its status. This prevents another transaction from changing the same row between the status check and the update.

It changes only expenses currently in `draft` status. It raises a clear exception if the ID does not exist or the expense has another status.

The procedure does not issue `COMMIT` or `ROLLBACK`. Transaction control remains with the caller.

## 2. Successful procedure call

```sql
BEGIN;

CALL org.submit_expense(5);

SELECT
    expense_id,
    status,
    updated_at
FROM org.expenses
WHERE expense_id = 5;
```

**Verified output:**

| expense_id | status | updated_at |
|---:|---|---|
| 5 | submitted | 2026-12-20 22:19:40.424957+05:30 |

The procedure successfully changed expense 5 from `draft` to `submitted`.

## 3. Automatic audit verification

The existing Q42 audit trigger recorded the update automatically.

```sql
SELECT
    audit_id,
    expense_id,
    operation,
    changed_by,
    definer_role,
    old_data ->> 'status' AS old_status,
    new_data ->> 'status' AS new_status,
    changed_at
FROM org.expense_audit
WHERE expense_id = 5
ORDER BY audit_id DESC
LIMIT 3;
```

**Verified latest audit record:**

| audit_id | expense_id | operation | changed_by | definer_role | old_status | new_status |
|---:|---:|---|---|---|---|---|
| 30 | 5 | UPDATE | postgres | postgres | draft | submitted |

The audit trigger captured the old and new status values, invoking role and definer identity.

## 4. Repeated submission test

```sql
CALL org.submit_expense(5);
```

**Verified error:**

```text
ERROR: Expense ID 5 cannot be submitted because its current status is submitted

SQL state: P0001
```

The procedure correctly rejected the repeated submission because the expense was no longer in `draft` status.

## 5. Rollback verification

The repeated-call error aborted the active transaction. The test transaction was rolled back:

```sql
ROLLBACK;
```

Verification:

```sql
SELECT expense_id, status, updated_at
FROM org.expenses
WHERE expense_id = 5;
```

**Verified output:**

| expense_id | status | updated_at |
|---:|---|---|
| 5 | draft | 2026-12-20 19:01:42.7541+05:30 |

The original expense state and timestamp were restored. The test audit entry was rolled back as part of the same transaction.

## 6. Missing-ID test

```sql
CALL org.submit_expense(999999);
```

**Verified error:**

```text
ERROR: Expense ID 999999 does not exist

SQL state: P0001
```

The procedure correctly rejected a nonexistent expense ID.

## 7. Verification of required behavior

| Requirement | Verified behavior |
|---|---|
| Procedure created | `org.submit_expense(INTEGER)` |
| Uses `CALL` | Successful and error-test calls executed |
| Draft-only submission | Only `draft` expenses can be submitted |
| Missing ID handling | Clear exception raised |
| Repeated submission handling | Clear exception raised |
| Row locking | `SELECT ... FOR UPDATE` |
| Audit integration | Existing Q42 trigger recorded the update |
| Transaction ownership | Caller controls commit and rollback |
| Baseline preservation | Expense 5 restored to `draft` |

# 45. Window function report

## Question

**45 Window function report**

Rank employees by spend within each department and month with DENSE_RANK; calculate each employee's running total across months with SUM OVER. Document tie behavior and specify a deterministic frame and ordering for the running total. Keep the report grain to one employee per month.

**Submit:** Window queries and checked tie/running-total examples.

## 1. Employee monthly spending and ranking

```sql
WITH employee_monthly_spend AS (
    SELECT
        e.employee_id,
        e.full_name,
        d.department_id,
        d.name AS department_name,
        DATE_TRUNC('month', ex.occurred_on)::date AS expense_month,
        SUM(ex.amount) AS monthly_spend
    FROM org.expenses AS ex
    INNER JOIN org.employees AS e
        ON e.employee_id = ex.employee_id
    INNER JOIN org.departments AS d
        ON d.department_id = e.department_id
    GROUP BY
        e.employee_id,
        e.full_name,
        d.department_id,
        d.name,
        DATE_TRUNC('month', ex.occurred_on)::date
)
SELECT
    employee_id,
    full_name,
    department_name,
    expense_month,
    monthly_spend,

    DENSE_RANK() OVER (
        PARTITION BY department_id, expense_month
        ORDER BY monthly_spend DESC
    ) AS department_month_rank,

    SUM(monthly_spend) OVER (
        PARTITION BY employee_id
        ORDER BY expense_month
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total

FROM employee_monthly_spend
ORDER BY
    department_name,
    expense_month,
    department_month_rank,
    employee_id;
```

### Explanation

The CTE first groups expenses by employee, department and month. This produces one row per employee per month with recorded expenses.

`DENSE_RANK()`:

- `PARTITION BY department_id, expense_month` creates a separate ranking for each department and month.
- `ORDER BY monthly_spend DESC` ranks the highest spending employee first.
- Employees with equal monthly spending receive the same rank.

`SUM() OVER`:

- `PARTITION BY employee_id` calculates a separate running total for each employee.
- `ORDER BY expense_month` processes each employee's months chronologically.
- `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` includes all previous rows and the current row in the cumulative total.

Because the report has one row per employee per month, the month ordering is unique within each employee's partition.

## 2. Verified business report output

The query returned **26 rows**.

Representative results:

| Employee | Department | Month | Monthly spend | Rank | Running total |
|---|---|---|---:|---:|---:|
| Rahul Sharma | IT | July | 23,000.00 | 1 | 23,000.00 |
| Rahul Sharma | IT | August | 8,300.00 | 3 | 31,300.00 |
| Rahul Sharma | IT | September | 30,000.00 | 1 | 61,300.00 |
| Sneha Singh | Finance | July | 23,000.00 | 1 | 23,000.00 |
| Sneha Singh | Finance | August | 8,900.00 | 1 | 31,900.00 |
| Sneha Singh | Finance | September | 5,200.00 | 2 | 37,100.00 |
| Ananya Roy | Marketing | July | 11,000.00 | 1 | 11,000.00 |
| Ananya Roy | Marketing | August | 5,500.00 | 2 | 16,500.00 |
| Ananya Roy | Marketing | September | 17,600.00 | 1 | 34,100.00 |

The running totals were checked against the monthly amounts.

For example, Rahul Sharma's running total is:

- July: ₹23,000
- August: ₹23,000 + ₹8,300 = ₹31,300
- September: ₹31,300 + ₹30,000 = ₹61,300

## 3. Check for actual ranking ties

```sql
WITH employee_monthly_spend AS (
    SELECT
        e.employee_id,
        e.full_name,
        d.department_id,
        d.name AS department_name,
        DATE_TRUNC('month', ex.occurred_on)::date AS expense_month,
        SUM(ex.amount) AS monthly_spend
    FROM org.expenses AS ex
    JOIN org.employees AS e
        ON e.employee_id = ex.employee_id
    JOIN org.departments AS d
        ON d.department_id = e.department_id
    GROUP BY
        e.employee_id,
        e.full_name,
        d.department_id,
        d.name,
        DATE_TRUNC('month', ex.occurred_on)::date
)
SELECT
    department_name,
    expense_month,
    monthly_spend,
    COUNT(*) AS employees_with_same_spend,
    STRING_AGG(full_name, ', ' ORDER BY full_name) AS employees
FROM employee_monthly_spend
GROUP BY
    department_id,
    department_name,
    expense_month,
    monthly_spend
HAVING COUNT(*) > 1
ORDER BY department_name, expense_month;
```

**Verified output:** No rows.

There were no employees with identical monthly spending in the same department and month in the current dataset.

## 4. Demonstrate DENSE_RANK tie behavior

A separate sample demonstrates how the function handles tied values without modifying the business dataset.

```sql
WITH sample_spend AS (
    SELECT *
    FROM (
        VALUES
            ('Employee A', 10000::NUMERIC),
            ('Employee B', 8000::NUMERIC),
            ('Employee C', 8000::NUMERIC),
            ('Employee D', 5000::NUMERIC)
    ) AS sample(employee_name, monthly_spend)
)
SELECT
    employee_name,
    monthly_spend,
    DENSE_RANK() OVER (
        ORDER BY monthly_spend DESC
    ) AS spend_rank
FROM sample_spend
ORDER BY monthly_spend DESC, employee_name;
```

**Verified output:**

| Employee | Monthly spend | DENSE_RANK |
|---|---:|---:|
| Employee A | 10,000 | 1 |
| Employee B | 8,000 | 2 |
| Employee C | 8,000 | 2 |
| Employee D | 5,000 | 3 |

Employees B and C have the same spending and therefore share rank 2. Employee D receives rank 3 rather than rank 4.

## 5. Running total and tie behavior

`DENSE_RANK()` is useful for ranking employees while preserving equal ranks for equal spending.

`SUM() OVER` calculates a cumulative total without collapsing the individual employee-month rows.

The explicit `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` frame defines exactly which rows contribute to each running total. Ordering by `expense_month` ensures chronological accumulation. The one-row-per-employee-per-month report grain avoids ambiguous month ordering within an employee's running total.

Question 46 — SQL Project Integration

1. Project overview

The Organization Expense Database was rebuilt and tested in a separate disposable PostgreSQL database named org_expenses_q46_test.

The original org_expenses database was kept untouched.

The purpose of this integration exercise was to verify that the database can be rebuilt, that its business reports return correct results, and that its integrity, transaction, privilege and trigger controls work as expected.

2. Clean rebuild log

Database preparation

A separate disposable database, org_expenses_q46_test, was created through pgAdmin.

The database-creation script was not executed because it contains a command to create the original database name. The disposable database was created manually instead.

Execution order

The following database components were executed in the documented order:

Order

Component

Purpose

Result

1

Schema creation

Create schema, tables, constraints and initial indexes

Successful

2

Seed data

Insert departments, employees, categories, projects and expenses

Successful

3

Programmability

Create functions, procedure and triggers

Successful

4

Indexes

Create workload-related indexes

Successful

5

Business reports

Execute ten reporting queries

Successful

6

Roles and permissions

Configure reader and writer permissions

Successful

7

Validation

Run separate expected-error tests

Tested separately

The performance experiment was kept in its dedicated performance database and was not mixed into the baseline reporting data.

Baseline database verification

Table

Rows

departments

6

employees

12

employee_profiles

6

categories

8

projects

5

employee_projects

12

expenses

42

Total expenses amount

286,000.00

3. Ten business reports and join explanations

Report 1 — Expense details

The report joins expenses with employees and categories.

INNER JOIN connects each expense to its employee.

INNER JOIN connects each expense to its category.

The result contains 42 expense records.

Both joins are appropriate because each expense must reference a valid employee and category.

Report 2 — Spending by category

The report uses a LEFT JOIN between categories and expenses.

A LEFT JOIN retains every category, including categories without expenses.

COUNT(expense_id) counts matching expenses, while COALESCE(SUM(amount), 0) displays zero for categories with no spending.

The report includes the Other category with zero expenses.

The live query change reversed the ordering from DESC to ASC. The verified output ranged from Other at 0.00 to Equipment at 107,200.00.

Report 3 — Monthly department spending

The report uses:

CROSS JOIN to generate every department-and-month combination.

LEFT JOIN to attach matching expense totals.

The CROSS JOIN creates a reporting grid of six departments and three months, producing 18 combinations.

The LEFT JOIN preserves combinations without expenses, including Operations and Research.

Report 4 — High-value expenses

This report filters expenses with an amount greater than 10,000.

It uses INNER JOIN to retrieve the employee and category information for each qualifying expense.

Seven records were returned.

Report 5 — Employees without expenses

This report uses NOT EXISTS to find employees for whom no matching expense record exists.

It returned:

Employee 110 — Meera Nair

Employee 111 — Rohan Das

NOT EXISTS is appropriate because it tests whether a related row exists without introducing duplicate employee rows.

Report 6 — Employee-manager hierarchy

This report uses a self LEFT JOIN on the employees table.

The first reference represents the employee, and the second reference represents the manager.

The LEFT JOIN retains employees who do not have a manager, with a NULL manager name.

All 12 employees were returned.

Report 7 — Project assignments

This report joins:

employee_projects to employees

employee_projects to projects

Both are INNER JOIN operations.

The junction table connects employees and projects through their foreign keys. The report returned 12 assignments.

Report 8 — Categories with zero spending

This report uses a LEFT JOIN between categories and expenses and filters for categories without matching expenses.

The result contains one category: Other.

Report 9 — Department spending

The report joins departments to employees and expenses using LEFT JOIN operations.

LEFT JOIN retains departments even when they have no employees or expenses.

Operations and Research both appear with zero expenses and zero spending.

Report 10 — Monthly employee spending rankings

The report joins expense records to employees and departments.

INNER JOIN retrieves matching employee and department information.

The query groups spending by employee, department and month, then uses the RANK() window function to rank employee spending within each department and month.

The report returned 26 employee-month records.

4. Integrity checks

Check 1 — Baseline counts and total

Verified results:

Departments: 6

Employees: 12

Employee profiles: 6

Categories: 8

Projects: 5

Employee-project assignments: 12

Expenses: 42

Total expense amount: 286,000.00

Check 2 — Foreign-key integrity

The following orphan-record checks returned zero:

Relationship

Orphan records

Expenses to employees

0

Expenses to categories

0

Employees to departments

0

Assignments to employees

0

Assignments to projects

0

Check 3 — Duplicate and required-field validation

All checks returned zero:

Duplicate employee emails

Duplicate employee codes

Duplicate category names

Expenses with invalid required fields

5. Transaction checks

Rollback test

A temporary expense was inserted inside a transaction.

The transaction was rolled back.

The subsequent verification showed that the inserted expense no longer existed.

Commit test

A valid temporary expense was inserted inside a transaction and committed.

The committed row was successfully retrieved.

It was subsequently removed, restoring the baseline database.

Final baseline verification returned:

42 expenses

Total amount: 286,000.00

6. Privilege checks

Two roles were verified: trainee_reader and trainee_writer.

Both roles had database CONNECT and schema USAGE permissions, without schema CREATE permission.

Permission on expenses

Reader

Writer

SELECT

Allowed

Allowed

INSERT

Denied

Allowed

UPDATE

Denied

Allowed

DELETE

Denied

Allowed

Both roles were checked for excessive privileges. Neither had superuser, database creation, role creation or login privileges.

The writer role also had no direct SELECT, INSERT, UPDATE or DELETE permission on expense_audit.

7. Trigger checks

Five triggers were verified on org.expenses:

Trigger

Event

Timing

trg_expense_audit_insert

INSERT

AFTER

trg_expense_audit_update

UPDATE

AFTER

trg_expense_audit_delete

DELETE

AFTER

trg_expense_timestamp

UPDATE

BEFORE

trg_protect_expense_state

UPDATE

BEFORE

Audit trigger

A temporary expense was inserted and the audit table recorded the INSERT operation with the new row snapshot.

The test was rolled back. Both the temporary expense and its audit record were absent afterward.

Timestamp trigger

An accepted description update caused updated_at to receive a timestamp.

The transaction was rolled back to preserve the original expense.

Protected-state trigger

An attempt to change the amount of an approved expense was rejected.

The PostgreSQL error was:

Approved expenses cannot change amount, category, employee, date or status

The error used SQLSTATE P0001.

The transaction was rolled back and the original expense values were preserved.

8. Expected-error tests — kept separate from the clean rebuild

These tests were performed separately to verify that invalid operations were rejected.

Test

Expected behavior

Verified result

Invalid expense band input

Reject nonpositive amount

Rejected with P0001

Approved expense amount change

Reject protected-field update

Rejected with P0001

Repeated expense submission

Reject an expense that is not draft

Rejected with P0001

Missing expense submission

Reject nonexistent expense ID

Rejected with P0001

Reader modification attempt

Deny UPDATE

Permission denied

Direct writer audit modification

Deny direct audit mutation

Permission denied

Restricted parent deletion

Prevent deletion when restricted child records exist

Rejected

These expected-error tests were not treated as clean-rebuild failures.

9. Entity Relationship Diagram

The rebuilt database contains eight tables.

The following ERD representation documents the verified primary-key and foreign-key relationships.

erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : has
    EMPLOYEES o|--o{ EMPLOYEES : manages
    EMPLOYEES ||--o| EMPLOYEE_PROFILES : has
    DEPARTMENTS ||--o{ PROJECTS : owns
    EMPLOYEES ||--o{ EMPLOYEE_PROJECTS : assigned
    PROJECTS ||--o{ EMPLOYEE_PROJECTS : includes
    EMPLOYEES ||--o{ EXPENSES : submits
    CATEGORIES ||--o{ EXPENSES : classifies

    DEPARTMENTS {
        int department_id PK
    }
    EMPLOYEES {
        int employee_id PK
        int department_id FK
        int manager_id FK
    }
    EMPLOYEE_PROFILES {
        int employee_id PK_FK
    }
    CATEGORIES {
        int category_id PK
    }
    PROJECTS {
        int project_id PK
        int department_id FK
    }
    EMPLOYEE_PROJECTS {
        int employee_id PK_FK
        int project_id PK_FK
    }
    EXPENSES {
        int expense_id PK
        int employee_id FK
        int category_id FK
    }
    EXPENSE_AUDIT {
        bigint audit_id PK
        int expense_id
    }

Relationship details

Eight foreign-key constraints were verified directly from PostgreSQL's system catalog.

Employees reference departments.

Employees reference other employees as managers.

Employee profiles reference employees.

Projects reference departments.

Employee-project assignments reference employees and projects.

Expenses reference employees and categories.

The employee_projects table implements a many-to-many relationship between employees and projects.

The audit table intentionally has no foreign key to expenses. This allows historical audit records to remain available even when an expense is deleted.

# Q47. ORM Theory and Model Design

## 1. Introduction to ORM

### What is an ORM?

ORM stands for **Object-Relational Mapper**. It is a programming technique that connects object-oriented programming languages with relational databases.

In Python, an ORM allows developers to work with database records as Python objects instead of writing SQL statements for every database operation.

For example, instead of manually writing:

```sql
INSERT INTO expenses (amount, description)
VALUES (250.50, 'Office supplies');
```

SQLAlchemy ORM allows us to create a Python object:

```python
expense = Expense(
    amount=Decimal("250.50"),
    description="Office supplies"
)

session.add(expense)
session.commit()
```

The ORM translates the object operations into SQL statements and communicates with the database.

### Why use an ORM?

An ORM provides several advantages:

1. **Less repetitive SQL:** Common database operations can be performed using Python objects.
2. **Maintainability:** Database logic can be organized into models and application modules.
3. **Relationships:** Related database tables can be represented through Python attributes.
4. **Database transactions:** Sessions help manage groups of database operations.
5. **Data consistency:** Model definitions and database constraints help maintain structured data.
6. **Productivity:** Developers can perform common CRUD operations without manually writing every SQL statement.

An ORM does not eliminate SQL. Understanding SQL is still important for writing efficient queries, debugging and analyzing database performance.

---

## 2. Object-Relational Impedance Mismatch

Object-relational impedance mismatch refers to the differences between how object-oriented programming languages represent data and how relational databases store data.

Python uses objects, classes, attributes and references. Relational databases use tables, rows, columns, primary keys and foreign keys.

### Example

In Python, an expense can be represented as an object:

```python
expense = Expense(
    amount=Decimal("500.00"),
    description="Travel expense"
)
```

In PostgreSQL, the same information is stored as a row:

| expense_id | amount | description |
|---|---:|---|
| 1 | 500.00 | Travel expense |

The Python object and database row represent the same business information, but their structures are different.

### Common differences

| Object-oriented programming | Relational database |
|---|---|
| Class | Table |
| Object | Row |
| Attribute | Column |
| Object identity | Primary key |
| Object reference | Foreign key relationship |
| Collection of objects | Query result |
| Inheritance | Tables and relational mapping |

### How does an ORM solve this?

An ORM maps Python classes to database tables and Python objects to database records.

For example:

- `Expense` Python class maps to the `expenses` table.
- An `Expense` object maps to one expense row.
- `expense_id` identifies the database record.
- A foreign key connects an expense to its category.
- A relationship attribute allows Python code to access the related category.

This makes it easier to work with relational data using Python's object-oriented approach.

---

## 3. SQLAlchemy Architecture

SQLAlchemy is a Python SQL toolkit and ORM. It provides both SQL-level database access and object-relational mapping.

The main components used in this project are Engine, database driver, connection pool and Session.

### 3.1 Engine

The Engine is the main entry point for database connectivity in SQLAlchemy.

It manages database connections and provides the interface between the application and the database.

Example:

```python
from sqlalchemy import create_engine

engine = create_engine(
    DATABASE_URL,
    pool_pre_ping=True
)
```

The Engine does not normally open a permanent database connection immediately. It obtains connections when database operations require them.

### 3.2 Database driver

A database driver is the software that allows Python to communicate with a particular database system.

For this project, PostgreSQL is the database and `pg8000` is the PostgreSQL driver.

The connection URL can use the following format:

```text
postgresql+pg8000://username:password@localhost:5432/cli_expenses
```

The driver translates communication between SQLAlchemy and PostgreSQL.

### 3.3 Connection pool

A connection pool manages reusable database connections.

Instead of repeatedly creating and closing physical connections for every operation, SQLAlchemy can reuse connections.

Benefits include:

- Reduced connection overhead.
- Better resource management.
- Improved application efficiency.
- Control over the number of simultaneous connections.

### 3.4 Session

A Session is the main ORM interface used to work with database objects.

It manages:

- Adding new objects.
- Retrieving database records.
- Updating objects.
- Deleting objects.
- Tracking object changes.
- Managing transactions.

Example:

```python
from sqlalchemy.orm import Session

with Session(engine) as session:
    expense = session.get(Expense, 1)
```

The context manager closes the Session when the block finishes. Database transactions still need to be committed or rolled back appropriately.

### 3.5 Identity map

The identity map ensures that a Session maintains one Python object instance for a particular database identity.

For example:

```python
expense_a = session.get(Expense, 1)
expense_b = session.get(Expense, 1)

print(expense_a is expense_b)
```

While the object remains present in the Session's identity map, the result is normally:

```text
True
```

Both variables refer to the same Python object instance.

This helps prevent inconsistent duplicate representations of the same database row within one Session.

The identity map is scoped to a Session; it is not a permanent application-wide cache.

### 3.6 Unit of work

The unit of work is the mechanism through which SQLAlchemy tracks changes to ORM objects and coordinates the SQL statements required to persist those changes.

For example:

```python
expense.amount = Decimal("750.00")
session.commit()
```

SQLAlchemy detects the changed amount and generates the appropriate SQL UPDATE statement.

The unit-of-work process helps organize multiple related changes into a transaction.

---

## 4. Comparison of Database Access Approaches

| Approach | Description | Advantages | Limitations |
|---|---|---|---|
| Raw SQL | SQL statements are written and executed directly. | Full SQL control; useful for complex queries and database-specific features. | More manual mapping and repetitive code. |
| SQLAlchemy Core | Uses SQLAlchemy's SQL expression language and schema tools. | Structured SQL construction with direct control over queries. | Does not provide the same object-oriented model workflow as the ORM. |
| SQLAlchemy ORM | Maps Python classes to database tables and works with objects. | Models, relationships, identity map and unit-of-work management. | Requires understanding of Session behavior and ORM query performance. |
| Django ORM | ORM integrated into the Django web framework. | Strong model system and convenient framework integration. | Often more framework infrastructure than a small standalone CLI needs. |
| Peewee | A lightweight Python ORM. | Simple API and relatively small learning curve. | Smaller ecosystem and fewer capabilities than SQLAlchemy for some advanced use cases. |

### Which approach is suitable for this project?

SQLAlchemy ORM is suitable for the Expense Tracker CLI because:

1. The project is written in Python.
2. The application needs structured `Expense` and `Category` models.
3. The application uses PostgreSQL.
4. The application needs CRUD operations.
5. The project requires transaction management.
6. SQLAlchemy supports database relationships and migration workflows.

SQLAlchemy Core and raw SQL remain useful for operations where direct query control is necessary, such as specialized reporting or performance-sensitive aggregate queries.

Django ORM is designed to work particularly well within Django applications. Peewee is a reasonable lightweight alternative, but SQLAlchemy is the selected ORM for this project.

---

## 5. Mapping the Week 1 Expense Tracker to SQLAlchemy Models

The Week 1 Expense Tracker originally used JSON files for operational storage.

The upgraded Project 2 replaces JSON operational storage with PostgreSQL and SQLAlchemy ORM.

The application retains the main business operations:

- Add expenses.
- List expenses.
- Search expenses.
- Calculate totals.
- Summarize expenses by category.
- Edit expenses.
- Delete expenses.
- Validate user input.
- Display readable error messages.

JSON is retained for importing and exporting data, not as the primary operational database.

### Main models

The project uses two minimum ORM models:

1. `Category`
2. `Expense`

### Category model

The Category model represents expense categories such as Food, Travel, Software and Training.

A category can be associated with multiple expenses.

Typical fields:

| Field | Purpose |
|---|---|
| category_id | Primary key |
| name | Category name |
| description | Optional category description |

### Expense model

The Expense model represents individual expense records.

Typical fields:

| Field | Purpose |
|---|---|
| expense_id | Generated primary key |
| category_id | Foreign key referencing Category |
| amount | Expense amount using NUMERIC(12,2) |
| expense_date | Date of the expense |
| description | Description of the expense |
| source_record_key | Unique, non-null key used to identify imported source records |

The amount uses PostgreSQL `NUMERIC(12,2)` and Python `Decimal` to preserve monetary precision.

For example:

```python
from decimal import Decimal

amount = Decimal("125.50")
```

Using `Decimal` is preferable to binary floating-point values for financial amounts because it avoids common floating-point representation errors.

### Example SQLAlchemy 2.x model design

```python
from datetime import date
from decimal import Decimal

from sqlalchemy import (
    Date,
    ForeignKey,
    Numeric,
    String,
    Text
)
from sqlalchemy.orm import (
    DeclarativeBase,
    Mapped,
    mapped_column,
    relationship
)


class Base(DeclarativeBase):
    pass


class Category(Base):
    __tablename__ = "categories"

    category_id: Mapped[int] = mapped_column(
        primary_key=True
    )

    name: Mapped[str] = mapped_column(
        String(100),
        unique=True,
        nullable=False
    )

    description: Mapped[str | None] = mapped_column(
        Text,
        nullable=True
    )

    expenses: Mapped[list["Expense"]] = relationship(
        back_populates="category"
    )


class Expense(Base):
    __tablename__ = "expenses"

    expense_id: Mapped[int] = mapped_column(
        primary_key=True
    )

    category_id: Mapped[int] = mapped_column(
        ForeignKey("categories.category_id"),
        nullable=False
    )

    amount: Mapped[Decimal] = mapped_column(
        Numeric(12, 2),
        nullable=False
    )

    expense_date: Mapped[date] = mapped_column(
        Date,
        nullable=False
    )

    description: Mapped[str] = mapped_column(
        Text,
        nullable=False
    )

    source_record_key: Mapped[str] = mapped_column(
        String(100),
        unique=True,
        nullable=False
    )

    category: Mapped["Category"] = relationship(
        back_populates="expenses"
    )
```

This is an illustrative model design showing the required mapping. The actual project model definitions and migration files are the authoritative implementation.

---

## 6. Foreign Keys vs ORM Relationships

Foreign keys and ORM relationships are connected concepts, but they are not the same thing.

### Foreign key

A foreign key is a database constraint that connects one table to another.

In the Expense Tracker:

```python
category_id: Mapped[int] = mapped_column(
    ForeignKey("categories.category_id")
)
```

This means the `category_id` value in the `expenses` table must reference a valid `category_id` in the `categories` table.

The database uses this constraint to protect referential integrity.

### ORM relationship

An ORM relationship is a Python-level mapping that allows objects to access related objects.

Example:

```python
category: Mapped["Category"] = relationship(
    back_populates="expenses"
)
```

This allows an expense object to access its category:

```python
print(expense.category.name)
```

The reverse relationship allows a category object to access its expenses:

```python
for expense in category.expenses:
    print(expense.description)
```

### Main differences

| Foreign key | ORM relationship |
|---|---|
| Defined at the database/schema level. | Defined in the Python ORM model. |
| Uses a column to reference another table's key. | Provides object-level navigation. |
| Enforces referential integrity. | Helps load and manage related objects. |
| Uses SQL constraints. | Uses SQLAlchemy relationship configuration. |

**Important:** A foreign key does not automatically create a Python relationship attribute. The ORM relationship must also be defined in the model.

---

## 7. Relationship Between Category and Expense

The relationship between Category and Expense is one-to-many.

- One category can contain many expenses.
- Each expense belongs to one category.

For example:

A Food category may contain multiple expenses:

- Lunch: ₹250.00
- Groceries: ₹1,200.00
- Dinner: ₹450.00

All three expenses reference the same category record.

### Relationship diagram

```mermaid
erDiagram
    CATEGORY ||--o{ EXPENSE : contains

    CATEGORY {
        int category_id PK
        string name
        string description
    }

    EXPENSE {
        int expense_id PK
        int category_id FK
        decimal amount
        date expense_date
        string description
        string source_record_key UK
    }
```

### Explanation

`CATEGORY` is the parent table.

`EXPENSE` is the child table.

The `category_id` column in the Expense table is a foreign key referencing the primary key of the Category table.

The ORM relationship allows the application to navigate between these objects without manually writing the join for every basic access.

---

## 8. Session, Object States and Database Changes

SQLAlchemy ORM objects can move through different states during their lifecycle.

### Transient

An object has been created in Python but has not been added to a Session.

```python
expense = Expense(
    amount=Decimal("250.00"),
    ...
)
```

### Pending

The object has been added to a Session but has not yet been inserted into the database.

```python
session.add(expense)
```

### Persistent

The object is associated with a Session and has a database identity.

```python
session.flush()
```

After the insert is flushed successfully, the object normally has its generated primary key.

### Deleted

The object has been marked for deletion within the Session.

```python
session.delete(expense)
```

The deletion is issued to the database during a flush and becomes permanent when the transaction commits.

### Detached

The object is no longer associated with its original Session.

For example, this can happen after the Session is closed.

A detached object can still contain loaded Python attributes, but it cannot automatically use that closed Session to load additional database information.

---

## 9. Difference Between flush() and commit()

`flush()` and `commit()` are different operations in SQLAlchemy.

### flush()

The `flush()` method sends pending SQL changes from the Session to the database within the current transaction.

It can:

- Insert new records.
- Update changed records.
- Delete marked records.
- Obtain generated primary keys.
- Detect certain database constraint violations.

Example:

```python
session.add(expense)

session.flush()

print(expense.expense_id)
```

After a successful flush, the generated ID may be available.

However, the transaction has not been committed. The changes can still be rolled back.

### commit()

The `commit()` method commits the current transaction.

Example:

```python
session.add(expense)

session.commit()
```

After a successful commit, the transaction's changes are committed to the database.

### Comparison

| flush() | commit() |
|---|---|
| Sends pending SQL statements to the database. | Commits the current transaction. |
| Does not finish the transaction. | Finishes the transaction successfully. |
| Changes can still be rolled back. | Changes are committed. |
| Can retrieve generated primary keys. | Makes the transaction permanent under normal database operation. |
| Does not necessarily make changes visible to other transactions. | Makes committed changes visible according to transaction isolation rules. |

### Example using flush() and rollback()

```python
with Session(engine) as session:
    try:
        expense = Expense(
            amount=Decimal("250.00"),
            ...
        )

        session.add(expense)

        session.flush()

        print("Generated ID:", expense.expense_id)

        session.rollback()

    except Exception:
        session.rollback()
        raise
```

The insert is sent to PostgreSQL during `flush()`, but the transaction is rolled back. Therefore, the inserted record is not retained.

### Example using commit()

```python
with Session(engine) as session:
    try:
        expense = Expense(
            amount=Decimal("250.00"),
            ...
        )

        session.add(expense)

        session.commit()

    except Exception:
        session.rollback()
        raise
```

The record is committed if the operation succeeds.

### Why is this distinction important?

Understanding the difference prevents accidental data loss and incomplete transactions.

For example, if an expense and a related database operation must succeed together, the application should commit only after all required operations succeed.

If one operation fails, the application can roll back the transaction so that partial changes are not retained.

---

## 10. Application of ORM Concepts to Project 2

The Expense Tracker CLI uses SQLAlchemy ORM to replace JSON operational storage with PostgreSQL.

The application architecture can be represented as:

```text
User
  |
  v
Command-Line Interface
  |
  v
Application / Service Layer
  |
  v
SQLAlchemy ORM Models
  |
  v
Session
  |
  v
Engine and Connection Pool
  |
  v
pg8000 Database Driver
  |
  v
PostgreSQL: cli_expenses
```

### How the components work together

1. The user selects an operation from the CLI.
2. The application validates the input.
3. The service layer creates or retrieves ORM objects.
4. A SQLAlchemy Session manages the database operation.
5. The Engine obtains a database connection.
6. The PostgreSQL driver communicates with PostgreSQL.
7. SQLAlchemy executes the required SQL statements.
8. The application commits successful transactions or rolls back failed ones.
9. The CLI displays the result to the user.

The database is named `cli_expenses` and is separate from the Organization Expense Database.

JSON remains available for import and export, but PostgreSQL is the operational source of truth.

---

## 11. Conclusion

An ORM provides a structured way to work with relational databases through Python objects.

SQLAlchemy ORM is appropriate for the Expense Tracker CLI because it supports model mapping, relationships, database sessions, transactions and PostgreSQL integration.

The `Category` and `Expense` models represent the main business entities. Their one-to-many relationship is enforced through a foreign key and represented in Python through ORM relationship attributes.

Understanding the Engine, driver, connection pool, Session, identity map, unit of work, object states, `flush()` and `commit()` is essential for building a reliable database-backed application.

Project 2 applies these concepts by replacing JSON operational storage with SQLAlchemy ORM and PostgreSQL while preserving JSON for import and export operations.

---

## 12. References

1. SQLAlchemy Documentation — ORM Quick Start: https://docs.sqlalchemy.org/en/20/orm/quickstart.html
2. SQLAlchemy Documentation — Session Basics: https://docs.sqlalchemy.org/en/20/orm/session_basics.html
3. SQLAlchemy Documentation — Basic Relationship Patterns: https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html
4. SQLAlchemy Documentation — Session State Management: https://docs.sqlalchemy.org/en/20/orm/session_state_management.html
5. PostgreSQL Documentation — Constraints: https://www.postgresql.org/docs/current/ddl-constraints.html
6. Python Documentation — Decimal: https://docs.python.org/3/library/decimal.html

# Q48 — ORM CRUD and Database Migration

## 1. Objective

The objective of this task was to replace the JSON-based operational storage of the Week 1 Expense Tracker CLI with SQLAlchemy 2.x ORM and PostgreSQL.

The application was upgraded to perform database operations through ORM models while preserving its existing command-line functionality.

## 2. Implementation

The application uses SQLAlchemy 2.x and PostgreSQL with the `pg8000` database driver.

Two ORM models were implemented:

- **Category:** Stores expense category information.
- **Expense:** Stores individual expense records, including category, amount, date and description.

The `Expense` model uses PostgreSQL `NUMERIC(12,2)` for monetary values and Python `Decimal` for accurate financial calculations.

A foreign key connects expenses to categories, and ORM relationships allow navigation between the two models.

## 3. CRUD Operations

The application implements all required CRUD operations:

| Operation | Implementation |
|---|---|
| Create | `add_expense()` |
| Read | `list_expenses()` |
| Search | `search_expenses()` |
| Update | `edit_expense()` |
| Delete | `delete_expense()` |

SQLAlchemy ORM statements and bound parameters are used for database operations. User input is handled as data rather than being directly concatenated into SQL statements.

Each service operation uses a short-lived SQLAlchemy session through `SessionLocal()`.

## 4. Database Migration

Alembic was integrated to manage version-controlled database schema changes.

The migration history includes:

- Initial expense tracker schema.
- Positive expense amount constraint.
- Source identifier support.
- Export identifier support.
- Source record key protection.

The migration history was verified using:

```powershell
alembic history --verbose
```

The current database migration status was verified using:

```powershell
alembic current
```

The database was confirmed to be at the latest migration revision.

## 5. CRUD Demonstration

The application was executed using:

```powershell
python main.py
```

The following operations were demonstrated through the CLI:

1. **Add:** Created a new expense with ID `206`, category ID `2`, amount `99.99`, date `2026-12-21`, and description `Q48 CRUD demonstration`.
2. **List:** Retrieved existing expense records from PostgreSQL.
3. **Search:** Used the CLI search function to search expense descriptions.
4. **Edit:** Updated expense `206` from `99.99` to `149.99`.
5. **Delete:** Successfully deleted expense `206` after confirmation.

The edit operation retained the original date, description and category because those fields were left blank.

## 6. Testing and Verification

The automated test suite was executed using:

```powershell
pytest -v
```

**Result: 21 tests passed.**

The tests covered:

- Expense listing and searching.
- Expense creation and validation.
- Missing category handling.
- Positive amount constraints.
- Transaction rollback.
- Persistence across database sessions.
- Expense editing and deletion.
- Category summary comparison with direct SQL.
- SQL-injection-like input handling.
- JSON import duplicate handling and rollback.

The application was also restarted to verify the database-backed CLI behavior. The deleted demonstration expense remained absent after restarting.

## 7. Conclusion

The Week 1 Expense Tracker CLI was successfully upgraded from JSON-based operational storage to a PostgreSQL-backed application using SQLAlchemy 2.x ORM.

The implementation provides complete CRUD functionality, short-lived database sessions, version-controlled Alembic migrations, financial precision using Decimal, and automated testing.

JSON is retained for import and export operations rather than being used as the primary operational storage mechanism.

The project demonstrates practical knowledge of ORM-based application development, relational database design, transaction management, migrations and database testing.

# Q49 — JSON Data Import

## 1. Objective

The objective of this task was to import expense records from the Week 1 JSON-based Expense Tracker into the new PostgreSQL database using SQLAlchemy ORM.

The import process was designed to preserve existing expense information, prevent duplicate records, validate financial data and maintain database consistency.

## 2. Import Implementation

The import functionality is implemented in:

`app/import_export.py`

The main function is:

`import_expenses_from_json(file_path)`

The application reads JSON records and validates the complete batch before inserting data into PostgreSQL.

The implementation uses a two-pass approach:

1. **Validation and normalization:** Validates identifiers, categories, amounts, dates and descriptions.
2. **Database import:** Checks for duplicates and inserts valid records within a single transaction.

## 3. Data Mapping Rules

The Week 1 JSON source file is:

`exports/sample_expenses.json`

The mapping rules are:

| JSON field | PostgreSQL field | Conversion or rule |
|---|---|---|
| `source_id` | `source_record_key` | Converted to string |
| `source_record_key` | `source_record_key` | Preserved when present |
| `export_id` | `export_id` | Parsed as UUID |
| `category` | `category_id` | Matched to existing category or created |
| `amount` | `amount` | Converted using `Decimal` |
| `expense_date` | `expense_date` | Parsed using ISO date format |
| `description` | `description` | Validated and trimmed |

If a source identifier is unavailable, the importer generates a deterministic checksum-based key using the file checksum and record position.

### Missing-date rule

If `expense_date` is missing or empty, the application uses `date.today()` as the expense date.

This rule is implemented explicitly and tested.

## 4. Financial Data Validation

Monetary values are converted using:

```python
Decimal(str(record.get("amount")))
```

The importer rejects:

- Invalid monetary values.
- Zero or negative amounts.
- Amounts with more than two decimal places.
- Amounts exceeding the `NUMERIC(12,2)` limit.

This preserves financial precision when transferring records from JSON into PostgreSQL.

## 5. Duplicate Handling

The importer uses two identifiers to protect imported records:

- `source_record_key`
- `export_id`

The duplicate-handling rules are:

- Identical records are skipped.
- Conflicting records are rejected.
- Existing source identifiers cannot be reassigned to a different export UUID.
- Duplicate export UUIDs are checked even when the source identifier differs.

The same JSON file was imported twice through the CLI.

**First import:**

```text
Import completed successfully!
Imported records: 0
Skipped records: 3
Imported total: 0.00
```

**Second import:**

```text
Import completed successfully!
Imported records: 0
Skipped records: 3
Imported total: 0.00
```

The three source records already existed in PostgreSQL, so both runs correctly skipped them instead of creating duplicates.

## 6. Transaction Rollback

The importer uses a transaction:

```python
with SessionLocal() as session:
    with session.begin():
        # Duplicate checks and database inserts
```

The automated rollback test uses a batch containing:

- A valid expense of `100.00`.
- An invalid expense of `-50.00`.

The importer raises a `ValueError` because the second record has a negative amount.

The test then checks PostgreSQL and confirms that neither record was inserted.

This verifies that the entire batch is rolled back when validation fails.

## 7. Source-to-Database Reconciliation

The original JSON file contained three records.

The database was queried using the preserved source identifiers.

**PostgreSQL verification output:**

```text
Matched records: 3
Records: [
    ('101', '250.50', 'Lunch at restaurant'),
    ('102', '120.00', 'Taxi fare'),
    ('103', '450.75', 'Grocery shopping')
]
Matched total: 821.25
```

### Reconciliation summary

| Reconciliation item | JSON source | PostgreSQL |
|---|---:|---:|
| Record count | 3 | 3 |
| Source ID 101 | 250.50 | 250.50 |
| Source ID 102 | 120.00 | 120.00 |
| Source ID 103 | 450.75 | 450.75 |
| Total amount | 821.25 | 821.25 |

The record count, identifiers and monetary totals match.

## 8. Automated Testing

The import tests are implemented in:

`tests/test_import_export.py`

The tests cover:

- Invalid batch rollback.
- Identical duplicate source identifiers.
- Conflicting source identifiers.
- Duplicate export UUIDs.
- Missing-date handling.
- Conflicting source and export identifiers.
- Checksum-based fallback identifiers.

The complete project test suite was executed:

```powershell
pytest -v
```

**Result: 21 passed.**

## 9. Conclusion

The JSON import functionality successfully transfers Week 1 expense data into PostgreSQL using SQLAlchemy ORM.

The implementation preserves source identifiers, converts financial values using Decimal, maps categories, handles missing dates, prevents duplicate imports and ensures transactional rollback for invalid batches.

Source-to-database reconciliation confirmed that all three sample records and their total amount of `821.25` match the original JSON data.

JSON is now used for data exchange rather than operational storage.

# Q50 – ORM Correctness and Review

## 1. PostgreSQL Test Database

A separate PostgreSQL test database named `cli_expenses_test` was created to perform ORM verification without modifying the main application database.

The database schema was created using the existing Alembic migration history.

The database was migrated successfully to:

`2a17f13023f6 (head)`

## 2. ORM Correctness and Automated Testing

The complete automated test suite was executed against the PostgreSQL test database.

**Test result: 21 passed, 0 failed.**

The tests verified:

- Expense creation, listing, searching, editing, and deletion.
- Rejection of zero and negative expense amounts.
- Rejection of expenses referencing missing categories.
- Transaction rollback when invalid data is submitted.
- Persistence of expense records across separate sessions.
- Duplicate-safe JSON import operations.
- Rollback of invalid import batches.
- Correct handling of missing expense dates.
- SQL-injection-like search input treated as ordinary data.

## 3. ORM and SQL Aggregate Comparison

The ORM category summary was compared with an equivalent PostgreSQL SQL aggregation query.

| Category | ORM total | SQL total |
|---|---:|---:|
| Food | 370.50 | 370.50 |
| Travel | 115.00 | 115.00 |
| Utilities | 90.00 | 90.00 |
| **Grand Total** | **575.50** | **575.50** |

Both methods returned identical results, confirming aggregation parity.

## 4. Lazy Loading vs Eager Loading

The `orm_loading_demo.py` script was used to compare SQL query counts.

The test database contained five expenses distributed across three categories.

| Loading strategy | SQL queries |
|---|---:|
| Lazy loading | 4 |
| Eager loading using `joinedload()` | 1 |

Lazy loading initially retrieves expenses and subsequently retrieves related categories when accessed. This can produce the N+1 query problem.

Eager loading uses `joinedload(Expense.category)` to retrieve expenses and their related categories together, reducing the number of SQL queries.

In this demonstration, eager loading reduced the query count by 75%.

## 5. SQL Injection Protection

The automated test:

`test_search_treats_sql_injection_like_input_as_data`

passed successfully.

SQLAlchemy parameterizes search values, ensuring SQL-injection-like input is treated as ordinary data rather than executable SQL.

## 6. Additional ORM Concepts

The ORM demonstration also verified:

- **Identity Map:** Retrieving the same expense twice within one session returned the same Python object.
- **Transient state:** A newly created ORM object was not yet associated with a session.
- **Pending state:** Adding the object to the session made it pending.
- **Persistent state:** Calling `flush()` sent the INSERT statement to PostgreSQL.
- **Detached state:** Expunging an object detached it from the session.
- **Unit of Work:** SQLAlchemy tracked object changes and managed database operations.
- **Rollback:** The temporary demonstration record was not permanently saved.

## 7. Conclusion

The Expense Tracker CLI successfully demonstrates SQLAlchemy 2.x ORM integration with PostgreSQL.

The project verifies CRUD operations, data integrity, transaction management, session persistence, JSON import safety, SQL/ORM aggregation parity, and query optimization.

The complete test suite passed all 21 tests, and the lazy-loading versus eager-loading demonstration confirmed the performance benefit of using `joinedload()` for related category records.