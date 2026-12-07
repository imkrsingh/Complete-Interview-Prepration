# R3. Types of Relationships (1-to-1, 1-to-Many, Many-to-Many)

**Interview Answer (Simple):**
Relational databases connect tables in three main ways. In a 1-to-1 relationship, one row in Table A matches at most one row in Table B (like a user and their passport). In 1-to-Many, one row in Table A links to many rows in Table B (like one user having many orders). In Many-to-Many, rows in both tables can link to many rows in the other, which requires a third junction table in between.

**Key Points:**
- **1-to-1:** Implemented using a Foreign Key with a `UNIQUE` constraint on the child table.
- **1-to-Many:** The most common type; the "Many" table holds a Foreign Key pointing to the "One" table.
- **Many-to-Many:** Uses a middle junction (bridge) table with two Foreign Keys (e.g., `students`, `courses`, `enrollments`).

**Example:**
```sql
CREATE TABLE enrollments (
  student_id INT REFERENCES students(id),
  course_id INT REFERENCES courses(id),
  PRIMARY KEY (student_id, course_id)
);
```

**Hindi Summary:**
Database mein teen main relationships hote hain: 1-to-1 (ek user ka ek profile), 1-to-Many (ek user ke kai orders), aur Many-to-Many (students aur courses). Many-to-Many banane ke liye beech mein ek teesri junction table banani padti hai.
