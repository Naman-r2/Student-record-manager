# Student Record Manager

A small command-line program for keeping student records in a PostgreSQL database. It is a single Python file that uses `psycopg2` to talk to the database and `tabulate` to print results as a table.

## What it does

Running the program opens a menu:

```
1. Add Student
2. View Students
3. Update Student
4. Delete Student
5. Search Students
6. Exit
```

- **Add** - asks for name, email, course and grade.
- **View** - lists every student, ordered by ID.
- **Update** - asks for a student ID, then each field in turn. Leave a field blank to keep its current value.
- **Delete** - removes a student by ID.
- **Search** - case-insensitive match on name or course (`ILIKE`), so `math` finds `Mathematics`.

All queries are parameterised.

## Table

One table, `students`:

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `SERIAL` | Primary key |
| `name` | `VARCHAR(100)` | Required |
| `email` | `VARCHAR(100)` | Required, unique |
| `course` | `VARCHAR(100)` | |
| `grade` | `VARCHAR(2)` | |
| `created_at` | `TIMESTAMP` | Defaults to the time the row was inserted |

## Setup

You need Python 3 and a running PostgreSQL server.

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   If `psycopg2` fails to build on your machine, `pip install psycopg2-binary` works as a drop-in replacement.

2. Create the database:

   ```bash
   psql -U postgres -c "CREATE DATABASE student_db;"
   ```

   The program creates the `students` table itself on startup if it does not exist. Alternatively, `schema.sql` creates both the database and the table in one go:

   ```bash
   psql -U postgres -f schema.sql
   ```

3. Set your connection details. They are in `DB_PARAMS` at the top of `student_manager.py`:

   ```python
   DB_PARAMS = {
       'dbname': 'student_db',
       'user': 'postgres',
       'password': 'your_password',
       'host': 'localhost',
       'port': '5432'
   }
   ```

   Replace `your_password` with the password of your PostgreSQL user. Do not commit a real password.

4. Run it:

   ```bash
   python student_manager.py
   ```

## Files

| File | Purpose |
| --- | --- |
| `student_manager.py` | The whole program: connection settings, one function per operation, and the menu loop |
| `schema.sql` | Creates the `student_db` database and the `students` table (run with `psql`) |
| `requirements.txt` | `psycopg2` and `tabulate` |

## Known limitations

- Adding a student with an email that already exists stops the program with a database error, because the unique-constraint violation is not caught.
- Entering something that is not a number when asked for a student ID also stops the program.
- Update and delete do not report whether the given ID existed.
