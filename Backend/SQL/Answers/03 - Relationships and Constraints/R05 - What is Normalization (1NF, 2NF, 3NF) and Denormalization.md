# R5. What is Normalization (1NF, 2NF, 3NF) and Denormalization

**Interview Answer (Simple):**
Normalization is the process of organizing tables to reduce duplicate data and prevent update anomalies. 1NF means each cell holds a single atomic value, 2NF removes partial dependencies on a composite key, and 3NF removes transitive dependencies where non-key columns depend on other non-key columns. Denormalization is the opposite—intentionally adding some redundancy back to make read queries faster by avoiding joins.

**Key Points:**
- **1NF (First Normal Form):** No repeating groups or arrays; every column has atomic (single) values.
- **2NF (Second Normal Form):** In 1NF + every non-key column depends on the entire Primary Key.
- **3NF (Third Normal Form):** In 2NF + non-key columns depend only on the Primary Key, not on each other.
- **Denormalization:** Trades extra storage and slower writes for much faster `SELECT` reads in analytics or high-traffic apps.

**Example:**
```sql
-- 3NF: store department_id in employees, not department_name
CREATE TABLE departments (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(50), dept_id INT REFERENCES departments(id));
```

**Hindi Summary:**
Normalization ka matlab hai data ko clean tables mein baantna taaki duplicate data na rahe—1NF mein single values, 2NF mein full primary key dependency, aur 3NF mein non-key columns aapas mein depend nahi karte. Denormalization mein hum speed badhane ke liye jaan-boojhkar thoda duplicate data rakhte hain taaki joins kam lagein.
