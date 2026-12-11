# R6. What is Self Join and when is it used

**Interview Answer (Simple):**
A Self Join is when a table is joined with itself using two different table aliases. It is used when rows inside the same table have a relationship with other rows in that very same table. The classic example is an `employees` table where each employee has a `manager_id` that points to another employee's `id` in the same table.

**Key Points:**
- **Same Table Twice:** You must give the table two different aliases (e.g., `e` and `m`) so SQL can tell them apart.
- **Common Use Cases:** Employee-manager hierarchies, category-subcategory trees, or comparing rows in the same table.
- **LEFT JOIN Often Used:** Use `LEFT JOIN` if top-level rows (like the CEO with `manager_id IS NULL`) should still appear.

**Example:**
```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

**Hindi Summary:**
Self Join tab hota hai jab ek hi table ko khud ke saath join kiya jaata hai, do alag aliases use karke. Yeh tab kaam aata hai jab ek hi table ki rows aapas mein linked hon—jaise `employees` table mein har employee ka `manager_id` kisi doosre employee ki `id` hota hai.
