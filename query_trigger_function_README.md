# PostgreSQL Triggers and Salary History

A hands-on PostgreSQL practice project that demonstrates how to create PL/pgSQL trigger functions, automatically record employee salary changes, and keep a history of employee deletions.

The project uses two tables:

- `trigger_employees` — stores employee details and current salaries.
- `salary_history` — records previous and new salary values, the operation type, and the time of the change.

## Table of Contents

- [Project Overview](#project-overview)
- [How It Works](#how-it-works)
- [Database Setup](#database-setup)
  - [1. Create the Employee Table](#1-create-the-employee-table)
  - [2. Insert Sample Employees](#2-insert-sample-employees)
  - [3. Create the Salary History Table](#3-create-the-salary-history-table)
- [Employee Deletion Function](#employee-deletion-function)
- [Trigger Function: Initial Version](#trigger-function-initial-version)
- [Prepare the History Table](#prepare-the-history-table)
- [Trigger Function: Update and Delete Logging](#trigger-function-update-and-delete-logging)
- [Create the Triggers](#create-the-triggers)
- [Test the Triggers](#test-the-triggers)
- [Important Notes](#important-notes)

---

## Project Overview

The goal is to use PostgreSQL triggers to automatically add a row to `salary_history` when an employee's salary changes or when an employee is deleted.

### Main concepts practiced

- `CREATE TABLE` and `INSERT`
- PL/pgSQL functions with `RETURNS TRIGGER`
- Trigger records: `OLD` and `NEW`
- Trigger operation variable: `TG_OP`
- `CREATE TRIGGER` with `AFTER`, `UPDATE`, and `DELETE`
- `IS DISTINCT FROM` for null-safe comparison
- `DROP FUNCTION` and `ALTER TABLE`

## How It Works

| Event | Values saved in `salary_history` | Operation |
|---|---|---|
| Salary is updated | Employee ID, old salary, new salary | `UPDATE` |
| Employee is deleted | Employee ID, old salary, `NULL` as new salary | `DELETE` |

The `changed_at` column automatically stores the time when the history row is created.

---

## Database Setup

### 1. Create the Employee Table

The `trigger_employees` table stores each employee's ID, name, and salary.

```sql
CREATE TABLE trigger_employees (
    employee_id SERIAL PRIMARY KEY,
    employee_name VARCHAR(100),
    salary NUMERIC(10, 2)
);
```

### 2. Insert Sample Employees

```sql
INSERT INTO trigger_employees (employee_name, salary)
VALUES
    ('Rahim', 30000),
    ('Karim', 40000),
    ('Nila', 50000);
```

### 3. Create the Salary History Table

This table stores the salary values captured by the trigger function.

```sql
CREATE TABLE salary_history (
    history_id SERIAL PRIMARY KEY,
    employee_id INT,
    old_salary NUMERIC(10, 2),
    new_salary NUMERIC(10, 2),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Employee Deletion Function

This SQL function deletes an employee using the supplied employee ID. It is a regular SQL function, not a trigger function.

```sql
CREATE OR REPLACE FUNCTION trigger_function_delete_id(
    p_employee_id INT
)
RETURNS VOID
LANGUAGE SQL
AS
$$
    DELETE FROM trigger_employees
    WHERE employee_id = $1;
$$;
```

**Call the function:**

```sql
SELECT trigger_function_delete_id(1);
```

This statement deletes the employee whose `employee_id` is `1`.

---

## Trigger Function: Initial Version

The original notes first define a basic trigger function that inserts the old and new salary values into `salary_history`.

```sql
CREATE OR REPLACE FUNCTION log_salary_changes()
RETURNS TRIGGER
LANGUAGE plpgsql
AS
$$
BEGIN
    INSERT INTO salary_history (
        employee_id,
        old_salary,
        new_salary
    )
    VALUES (
        OLD.employee_id,
        OLD.salary,
        NEW.salary
    );

    RETURN NEW;
END;
$$;
```

This is the initial version. The later `log_salary_changes_emp()` function replaces it with handling for both `UPDATE` and `DELETE` operations.

## Prepare the History Table

Add an `operation` column so the history table can identify what caused each record to be inserted.

```sql
ALTER TABLE salary_history
ADD COLUMN IF NOT EXISTS operation VARCHAR(10);
```

The initial function is no longer needed after moving to the combined update/delete trigger function, so remove it:

```sql
DROP FUNCTION IF EXISTS log_salary_changes();
```

> **Syntax clarification:** PostgreSQL uses `DROP FUNCTION` to remove a function. `DROP TRIGGER` is used to remove a trigger attached to a table.

---

## Trigger Function: Update and Delete Logging

The updated function checks `TG_OP` to determine which database operation fired the trigger.

- For `UPDATE`, it records a history row only when the salary has actually changed.
- For `DELETE`, it records the employee's previous salary and stores `NULL` as the new salary.

```sql
CREATE OR REPLACE FUNCTION log_salary_changes_emp()
RETURNS TRIGGER
LANGUAGE plpgsql
AS
$$
BEGIN
    -- When salary is updated
    IF TG_OP = 'UPDATE' THEN

        IF OLD.salary IS DISTINCT FROM NEW.salary THEN
            INSERT INTO salary_history (
                employee_id,
                old_salary,
                new_salary,
                operation
            )
            VALUES (
                OLD.employee_id,
                OLD.salary,
                NEW.salary,
                'UPDATE'
            );
        END IF;

        RETURN NEW;

    -- When an employee is deleted
    ELSIF TG_OP = 'DELETE' THEN

        INSERT INTO salary_history (
            employee_id,
            old_salary,
            new_salary,
            operation
        )
        VALUES (
            OLD.employee_id,
            OLD.salary,
            NULL,
            'DELETE'
        );

        RETURN OLD;
    END IF;

    RETURN NULL;
END;
$$;
```

### Understanding the trigger variables

| Variable | Meaning |
|---|---|
| `OLD` | The row values before an `UPDATE` or `DELETE`. |
| `NEW` | The new row values during an `INSERT` or `UPDATE`. |
| `TG_OP` | The operation that fired the trigger, such as `UPDATE` or `DELETE`. |

`IS DISTINCT FROM` compares two values safely even when one of them is `NULL`.

---

## Create the Triggers

### 1. Salary Update Trigger

This trigger runs after the salary column is updated on an employee row.

```sql
CREATE TRIGGER trg_salary_update
AFTER UPDATE OF salary
ON trigger_employees
FOR EACH ROW
EXECUTE FUNCTION log_salary_changes_emp();
```

### 2. Employee Delete Trigger

This trigger runs after an employee row is deleted.

```sql
CREATE TRIGGER trg_salary_delete
AFTER DELETE
ON trigger_employees
FOR EACH ROW
EXECUTE FUNCTION log_salary_changes_emp();
```

Both triggers use the same trigger function. The function distinguishes the operation through `TG_OP`.

---

## Test the Triggers

### 1. View the Employee Records

```sql
SELECT *
FROM trigger_employees;
```

### 2. Update an Employee's Salary

The following statement changes employee `2`'s salary to `35000`. The update trigger records the old and new salary values.

```sql
UPDATE trigger_employees
SET salary = 35000
WHERE employee_id = 2;
```

### 3. Check the Salary History

```sql
SELECT *
FROM salary_history;
```

For the update above, the history row should contain the employee ID, the previous salary (`40000.00`), the new salary (`35000.00`), and the operation `UPDATE`.

### 4. Delete an Employee

```sql
DELETE FROM trigger_employees
WHERE employee_id = 3;
```

The delete trigger records the employee's previous salary, sets `new_salary` to `NULL`, and stores `DELETE` as the operation.

### 5. Review the Final Results

```sql
-- Current employees
SELECT *
FROM trigger_employees;

-- Recorded salary updates and deletions
SELECT *
FROM salary_history
ORDER BY history_id;
```

---

## Important Notes

1. Run the setup statements in order so that the tables and functions exist before they are used.
2. The call `SELECT trigger_function_delete_id(1);` deletes employee `1`. In the supplied sequence, this call occurs before the audit triggers are created, so that deletion is not recorded by `trg_salary_delete`.
3. The update trigger only writes a history row when `OLD.salary` and `NEW.salary` are different.
4. The delete trigger uses `OLD.salary` because the row is being removed; there is no new employee row to read.
5. The supplied `salary_history` table does not declare a foreign key to `trigger_employees`. This allows history rows to remain after an employee is deleted.
6. The original command `drop trigger function log_salary_changes` was not valid PostgreSQL syntax. It has been formatted as `DROP FUNCTION IF EXISTS log_salary_changes();`.

---

**Database:** PostgreSQL  
**Language:** SQL / PL/pgSQL  
**Topic:** Trigger Functions and Audit Logging
