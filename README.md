# Student Database

A SQLite and Python project that manages students, courses, enrollments and support tickets, with a command-line menu to add, search and delete students.

## What it includes
- 4 tables (students, courses, enrollments, tickets) with primary keys, foreign keys and CHECK constraints
- 10+ SQL queries: JOIN, GROUP BY, HAVING, subqueries, ORDER BY, LIMIT, UPDATE
- Ticket tracking with priority and status, sorted by urgency
- A menu app for adding, searching, listing and deleting students (parameterized queries)

## How to run
1. Install Python 3
2. `python student_db.py` (creates the database with sample data)
3. `python tickets.py` (adds the tickets table)
4. `python queries.py` (runs the analysis queries)
5. `python app.py` (opens the menu app)

Note: `student_db.py` resets the database each time it runs. All names and emails are sample data.

## Screenshots
![Queries](queries.png)
![Menu](menu.png)

## Built with
Python, SQLite, SQL
