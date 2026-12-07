# SQL6. What is Normalization?

**Interview Answer (Simple):**
Normalization is the process of organizing database tables to reduce duplicate data and avoid update mistakes.
Instead of repeating a customer's address in every order row, we keep customer details in a `users` table and link them by `user_id`.
If the customer changes their address, we only update one place instead of hundreds of rows.
The most common levels are 1NF (atomic values), 2NF (no partial dependencies), and 3NF (no transitive dependencies).

**Key Points:**
- Removes redundant data and saves storage space.
- Prevents insert, update, and delete anomalies (inconsistent data).
- Common normal forms: **1NF** (one value per cell), **2NF**, and **3NF**.
- Over-normalizing can require too many joins, so sometimes teams denormalize slightly for read speed.

**Example:**
```sql
CREATE TABLE users (id INT PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE orders (id INT PRIMARY KEY, user_id INT REFERENCES users(id), total DECIMAL);
```

**Hindi Summary:**
Normalization ka matlab hai database tables ko is tarah organize karna ki duplicate data na rahe aur data update karna aasaan ho.
Jaise har order mein user ka address repeat karne ke bajaye, `users` alag table mein rakhte hain aur `user_id` se link karte hain.
Normally apps mein 3NF (Third Normal Form) tak normalize kiya jaata hai.
