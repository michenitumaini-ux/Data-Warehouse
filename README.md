# Data Warehouse Project

This repository contains a simple **SQLite database** (`data_warehouse.db`) with an `employees` table.  
It is intended as a starting point for learning about **data warehousing, querying, and analytics**.

---

## 🗂️ Database Schema

**Table: `employees`**

| Column | Type    | Description                 |
|--------|---------|-----------------------------|
| `id`   | INTEGER | Unique identifier for record |
| `name` | TEXT    | Employee’s name             |
| `age`  | INTEGER | Employee’s age              |
| `salary` | INTEGER | Employee’s salary          |

---

## ⚙️ Usage

### 1. Clone the repository
```bash
git clone https://github.com/michenitumaini-ux/Data-Warehouse.git
cd Data-Warehouse
2. Open the database
You can explore the database using SQLite CLI, DB Browser for SQLite, or programmatically (Python, R, etc.).

Using SQLite CLI:
bash
Copy code
sqlite3 data_warehouse.db
List tables:

sql
Copy code
.tables
Inspect table schema:

sql
Copy code
PRAGMA table_info(employees);
Query data:

sql
Copy code
SELECT * FROM employees LIMIT 10;
Using Python:
python
Copy code
import sqlite3

# Connect to database
conn = sqlite3.connect("data_warehouse.db")
cursor = conn.cursor()

# Query data
cursor.execute("SELECT * FROM employees LIMIT 10")
rows = cursor.fetchall()
print(rows)
✅ Requirements
SQLite (comes preinstalled with Python)

[Optional] Python 3.8+ for programmatic access

[Optional] DB Browser for SQLite (GUI)

🚀 Possible Extensions
Add more tables to simulate a star schema (e.g., departments, salaries history).

Write SQL queries for reporting and analytics.

Integrate with Python/Pandas for ETL and data visualization.

📄 License
This project is licensed under the MIT License.
