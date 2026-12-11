# SQL5. What is ACID in Databases?

**Interview Answer (Simple):**
ACID is a set of four rules that keep database transactions safe and reliable, even if a server crashes halfway.
Atomicity means all steps in a transaction succeed together, or none of them happen at all.
Consistency ensures data always follows table rules, Isolation keeps concurrent transactions from messing each other up, and Durability means saved data stays saved.
For example, in a bank transfer, money should never leave one account without arriving in the other.

**Key Points:**
- **Atomicity:** All-or-nothing execution (rollback on failure).
- **Consistency:** Data moves from one valid state to another, obeying constraints.
- **Isolation:** Parallel transactions do not interfere with each other.
- **Durability:** Once committed, data survives crashes or power loss.

**Example:**
```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT; -- If either fails, ROLLBACK undoes both
```

**Hindi Summary:**
ACID chaar rules hain jo database transactions ko safe aur reliable banate hain: Atomicity, Consistency, Isolation, aur Durability.
Atomicity ka matlab hai ya toh poora transaction hoga ya bilkul nahi (all-or-nothing), jaise bank transfer.
Durability ensure karti hai ki ek baar `COMMIT` hone ke baad data crash ke baad bhi safe rahe.
