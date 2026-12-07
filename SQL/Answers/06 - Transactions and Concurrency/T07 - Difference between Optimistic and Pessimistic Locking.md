# T7. Difference between Optimistic and Pessimistic Locking

**Interview Answer (Simple):**
Pessimistic locking assumes conflicts will happen, so it locks the row upfront using `FOR UPDATE` until the transaction finishes. Optimistic locking assumes conflicts are rare, so it does not lock the row; instead, it checks a version number or timestamp when saving. If someone else changed the row in between, the update affects zero rows and the app retries.

**Key Points:**
- **Pessimistic:** Locks rows during read; best for high-contention data like bank balances or ticket seats.
- **Optimistic:** No DB lock held while thinking; best for low-contention web forms and APIs.
- Optimistic locking usually uses a `version` integer column in the `WHERE` clause.
- Pessimistic locking risks deadlocks and waiting; optimistic locking requires retry logic on conflict.

**Example:**
```sql
-- Optimistic locking update using a version column
UPDATE products
SET stock = stock - 1, version = version + 1
WHERE id = 10 AND version = 3;
-- If 0 rows updated, another user changed it first -> retry!
```

**Hindi Summary:**
Pessimistic locking mein hum maan ke chalte hain ki conflict hoga, isliye `FOR UPDATE` se row lock kar dete hain.
Optimistic locking mein lock nahi lagate, balki update karte waqt `version` column check karte hain.
High conflict wale cases (jaise payment) mein pessimistic, aur normal web forms mein optimistic use hota hai.
