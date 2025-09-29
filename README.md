# Task Manager Database

## 📌 Database Information

- **Database Name**: `task_manager`
- **Tables**:
  1. **users**
     - Columns: `id`, `name`, `email`, `created_at`
  2. **tasks**
     - Columns: `id`, `user_id`, `title`, `description`, `status`, `created_at`

## 🔗 Relationship

- One-to-Many (`1:N`) relationship between **users** and **tasks**.
- One user can have multiple tasks.
- Implemented using a **foreign key**:
  ```sql
  ALTER TABLE tasks
  ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
  ```

## Sample Users

| id  | name               | email              | created_at          |
| --- | ------------------ | ------------------ | ------------------- |
| 1   | Arif Hasan         | arif@example.com   | 2025-09-29 10:06:19 |
| 2   | Nadia Rahman       | nadia@example.com  | 2025-09-29 10:06:19 |
| 3   | Mahmud Shakil Khan | shakil@example.com | 2025-09-29 10:06:19 |

## ✅ Sample Tasks

| id  | user_id | title                   | description                   | status      | created_at          |
| --- | ------- | ----------------------- | ----------------------------- | ----------- | ------------------- |
| 1   | 1       | Finish report           | Complete monthly sales report | completed   | 2025-09-29 10:06:19 |
| 3   | 1       | Team meeting            | Weekly sync with team         | completed   | 2025-09-29 10:06:19 |
| 4   | 2       | Design mockup           | Homepage UI mockup            | in_progress | 2025-09-29 10:06:19 |
| 5   | 2       | Write tests             | Unit tests for payment module | pending     | 2025-09-29 10:06:19 |
| 6   | 3       | Prepare class materials | Slides + exercises            | completed   | 2025-09-29 10:06:19 |
| 7   | 3       | Deploy update           | Deploy release v2.1           | pending     | 2025-09-29 10:06:19 |
| 8   | 3       | Database backup         | Take backup and verify        | completed   | 2025-09-29 10:06:19 |

---

## 🔍 SQL Queries

### 1. Select all tasks

```sql
SELECT * FROM tasks;
```

### 2. Update a task’s status

```sql
UPDATE tasks SET status = 'completed' WHERE id = 5;
```

### 3. Delete a task

```sql
DELETE FROM tasks WHERE id = 7;
```

### 4. Show tasks with Sorting and Limit

```sql
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 5;
```

### 5. Aggregator Functions

```sql
SELECT user_id, COUNT(*) AS total_tasks
FROM tasks
GROUP BY user_id;
```

### 6. Inner Join

```sql
SELECT u.name, t.title, t.status
FROM users u
INNER JOIN tasks t ON u.id = t.user_id;
```

### 7. Left Join

```sql
SELECT u.name, t.title
FROM users u
LEFT JOIN tasks t ON u.id = t.user_id;
```

### 8. Right Join

```sql
SELECT u.name, t.title
FROM users u
RIGHT JOIN tasks t ON u.id = t.user_id;
```

---

## 📂 Export & Import

- **Export**:  
  Used `pg_dump` in **Plain format** to generate `task_manager.sql`.

- **Import**:
  1. Create empty database `task_manager`.
  2. Open **Query Tool** → Load `task_manager.sql`.
  3. Run the file (F5).
  4. Database + Tables + Data restored successfully.

---

## 📝 Summary

In this assignment:

- I created a PostgreSQL database named **task_manager**.
- Designed two tables: `users` and `tasks` with a **1:N relationship**.
- Inserted 3 users and multiple tasks.
- Performed basic SQL operations: SELECT, UPDATE, DELETE.
- Used Sorting, Pagination, Aggregates.
- Demonstrated INNER JOIN, LEFT JOIN, and RIGHT JOIN.
- Successfully exported and imported the database as `.sql`.
