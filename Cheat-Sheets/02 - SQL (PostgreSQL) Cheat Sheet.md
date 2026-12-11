# ⚡ SQL (PostgreSQL) — Complete Cheat Sheet (95 Q&As)

> Every single question from **SQL (PostgreSQL)** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - SQL Fundamentals

### 1. [F1. What is PostgreSQL and how does it differ from MySQL](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F01%20-%20What%20is%20PostgreSQL%20and%20how%20does%20it%20differ%20from%20MySQL.md)
PostgreSQL is a powerful, open-source relational database that strictly follows SQL standards. While both PostgreSQL and MySQL store data in tables, PostgreSQL is known for handling complex queries, custom data types, and JSON very well. MySQL is often chosen for simpler, read-heavy web apps because it is easy to set up and fast for basic reads.

**Hindi Recall:** PostgreSQL ek advanced open-source database hai jo complex queries aur JSONB jaise data types ko bahut achhe se handle karta hai. MySQL simple aur read-heavy websites ke liye fast aur easy hai, jabki PostgreSQL data integrity aur complex backend systems ke liye best maana jaata hai.

### 2. [F2. Difference between Database, Schema and Table](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F02%20-%20Difference%20between%20Database%2C%20Schema%20and%20Table.md)
A Database is the top-level container that holds everything for a project, like users, permissions, and data. Inside a database, a Schema acts like a folder that groups related tables together so names do not clash. A Table is the actual grid of rows and columns where your data is stored.

**Hindi Recall:** Database sabse bada container hai jisme poora project ka data rehta hai. Uske andar Schema ek folder ki tarah hota hai jo tables ko organize karta hai (default `public` hota hai), aur Table woh asli jagah hai jahan rows aur columns mein data store hota hai.

### 3. [F3. Common PostgreSQL Data Types (INT, VARCHAR, TEXT, BOOLEAN, TIMESTAMP, UUID)](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F03%20-%20Common%20PostgreSQL%20Data%20Types%20(INT%2C%20VARCHAR%2C%20TEXT%2C%20BOOLEAN%2C%20TIMESTAMP%2C%20UUID).md)
PostgreSQL gives us specific data types so each column only stores valid data. We use `INT` for whole numbers, `VARCHAR(n)` or `TEXT` for strings, and `BOOLEAN` for true or false values. For dates and times we use `TIMESTAMP`, and for unique global IDs we use `UUID`.

**Hindi Recall:** PostgreSQL mein har column ka data type fix hota hai taaki galat data save na ho. Numbers ke liye `INT`, text ke liye `VARCHAR` ya `TEXT`, true/false ke liye `BOOLEAN`, date-time ke liye `TIMESTAMP`, aur unique IDs ke liye `UUID` use hota hai.

### 4. [F4. Basic CRUD Commands (INSERT, SELECT, UPDATE, DELETE)](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F04%20-%20Basic%20CRUD%20Commands%20(INSERT%2C%20SELECT%2C%20UPDATE%2C%20DELETE).md)
CRUD stands for Create, Read, Update, and Delete, which are the four basic operations in any database. In SQL, we use `INSERT` to add new rows, `SELECT` to read data, `UPDATE` to modify existing rows, and `DELETE` to remove rows. Always remember to use a `WHERE` clause with `UPDATE` and `DELETE` so you do not accidentally change every row in the table.

**Hindi Recall:** CRUD ka matlab hai Create, Read, Update aur Delete. SQL mein naya data daalne ke liye `INSERT`, dekhne ke liye `SELECT`, badalne ke liye `UPDATE`, aur hatane ke liye `DELETE` use hota hai—aur `UPDATE`/`DELETE` mein `WHERE` lagana bahut zaroori hai.

### 5. [F5. How do WHERE, ORDER BY, LIMIT and OFFSET work](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F05%20-%20How%20do%20WHERE%2C%20ORDER%20BY%2C%20LIMIT%20and%20OFFSET%20work.md)
These four clauses help us filter, sort, and paginate query results. `WHERE` filters which rows we want, and `ORDER BY` sorts them in ascending or descending order. `LIMIT` restricts how many rows come back, while `OFFSET` skips a set number of rows—together they are commonly used for pagination.

**Hindi Recall:** `WHERE` rows ko filter karta hai, `ORDER BY` unhe sort karta hai (`ASC` ya `DESC`), `LIMIT` batata hai kitni rows chahiye, aur `OFFSET` shuru ki kuch rows skip karta hai. Pagination banane ke liye `LIMIT` aur `OFFSET` saath mein use hote hain.

### 6. [F6. What is DISTINCT and Aliases (AS)](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F06%20-%20What%20is%20DISTINCT%20and%20Aliases%20(AS).md)
`DISTINCT` is used in a `SELECT` query to remove duplicate rows and return only unique values. An Alias, created with the `AS` keyword, gives a temporary, readable nickname to a column or table for that query only. Aliases make long column names, calculated fields, and table joins much cleaner to read.

**Hindi Recall:** `DISTINCT` duplicate values ko hata kar sirf unique values dikhata hai. `AS` (Alias) kisi column ya table ko query ke dauran ek temporary chhota ya readable naam dene ke liye use hota hai, isse actual database change nahi hota.

### 7. [F7. How does NULL handling work (IS NULL, COALESCE, NULLIF)](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F07%20-%20How%20does%20NULL%20handling%20work%20(IS%20NULL%2C%20COALESCE%2C%20NULLIF).md)
In SQL, `NULL` means a missing or unknown value—it is not zero and not an empty string. Because `NULL` is unknown, `= NULL` never works; we must use `IS NULL` or `IS NOT NULL` to check for it. We use `COALESCE` to provide a fallback value when something is `NULL`, and `NULLIF` to turn a specific value into `NULL`.

**Hindi Recall:** SQL mein `NULL` ka matlab missing ya unknown value hai, zero ya empty string nahi. Isko check karne ke liye `IS NULL` lagate hain, `NULL` ki jagah default value dikhane ke liye `COALESCE` use hota hai, aur `NULLIF` division-by-zero jaise errors se bachne ke kaam aata hai.

### 8. [F8. Difference between DELETE, TRUNCATE and DROP](../Backend/SQL/Answers/01%20-%20SQL%20Fundamentals/F08%20-%20Difference%20between%20DELETE%2C%20TRUNCATE%20and%20DROP.md)
All three remove data, but at very different levels. `DELETE` removes specific rows using a `WHERE` clause and can be rolled back in a transaction. `TRUNCATE` quickly wipes out all rows in a table while keeping the table structure, and `DROP` deletes the entire table—both data and structure—from the database.

**Hindi Recall:** `DELETE` `WHERE` condition ke hisaab se specific rows hatata hai. `TRUNCATE` poori table ka saara data ek saath saaf kar deta hai par table ka structure rakhta hai, jabki `DROP` poori table aur uska structure dono permanently hata deta hai.

## 02 - Querying and Aggregates

### 9. [Q1. What are Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)](../Backend/SQL/Answers/02%20-%20Querying%20and%20Aggregates/Q01%20-%20What%20are%20Aggregate%20Functions%20(COUNT%2C%20SUM%2C%20AVG%2C%20MIN%2C%20MAX).md)
Aggregate functions take a set of rows and calculate a single summary value from them. The five most common ones are `COUNT` for counting rows, `SUM` for adding numbers, `AVG` for the average, `MIN` for the smallest value, and `MAX` for the largest value. Except for `COUNT(*)`, these functions automatically ignore `NULL` values.

**Hindi Recall:** Aggregate functions bahut saari rows ko combine karke ek single summary result dete hain. `COUNT` rows ginta hai, `SUM` total nikalta hai, `AVG` average deta hai, aur `MIN`/`MAX` sabse chhoti ya badi value batate hain (`COUNT(*)` ke alawa sab `NULL` ko ignore karte hain).

### 10. [Q2. How does GROUP BY work](../Backend/SQL/Answers/02%20-%20Querying%20and%20Aggregates/Q02%20-%20How%20does%20GROUP%20BY%20work.md)
`GROUP BY` splits rows into groups that share the same value in one or more columns, so we can run aggregate functions on each group separately. For example, instead of getting the total sales for the whole company, `GROUP BY` lets us get total sales per department or per month. Any column in `SELECT` that is not inside an aggregate function must be listed in `GROUP BY`.

**Hindi Recall:** `GROUP BY` ek jaisi values wali rows ka group banata hai taaki hum har group par alag se `COUNT`, `SUM`, ya `AVG` nikal sakein. Rule yeh hai ki `SELECT` mein jo bhi normal column ho (aggregate ke bina), woh `GROUP BY` mein hona zaroori hai.

### 11. [Q3. Difference between WHERE and HAVING](../Backend/SQL/Answers/02%20-%20Querying%20and%20Aggregates/Q03%20-%20Difference%20between%20WHERE%20and%20HAVING.md)
Both `WHERE` and `HAVING` filter data, but they run at different stages of a query. `WHERE` filters individual rows before any grouping happens, so it cannot use aggregate functions like `SUM` or `COUNT`. `HAVING` filters groups after `GROUP BY` has run, which is why we use `HAVING` for conditions on aggregate values.

**Hindi Recall:** `WHERE` grouping se pehle individual rows ko filter karta hai, isliye isme `COUNT` ya `SUM` use nahi kar sakte. `HAVING` `GROUP BY` ke baad groups ko filter karta hai, isliye aggregate conditions hamesha `HAVING` mein lagti hain.

### 12. [Q4. How does CASE WHEN work in SQL](../Backend/SQL/Answers/02%20-%20Querying%20and%20Aggregates/Q04%20-%20How%20does%20CASE%20WHEN%20work%20in%20SQL.md)
`CASE WHEN` is SQL's version of an `if-else` statement. It checks conditions one by one from top to bottom and returns the result for the first condition that is true. If none of the conditions match, it returns the `ELSE` value, or `NULL` if no `ELSE` is provided.

**Hindi Recall:** `CASE WHEN` SQL mein `if-else` ki tarah kaam karta hai. Yeh upar se neeche conditions check karta hai aur pehli true condition ka result deta hai; agar koi match na ho toh `ELSE` wali value (ya `NULL`) milti hai, aur end mein `END` likhna zaroori hota hai.

### 13. [Q5. Common String, Date and Math Functions in PostgreSQL](../Backend/SQL/Answers/02%20-%20Querying%20and%20Aggregates/Q05%20-%20Common%20String%2C%20Date%20and%20Math%20Functions%20in%20PostgreSQL.md)
PostgreSQL has built-in functions to format text, work with dates, and do math directly in queries. For strings we commonly use `LOWER`, `UPPER`, `TRIM`, and `CONCAT`; for dates we use `NOW()`, `CURRENT_DATE`, `DATE_TRUNC`, and `AGE`; and for math we use `ROUND`, `CEIL`, `FLOOR`, and `ABS`. Using these in SQL saves us from having to transform simple data in application code.

**Hindi Recall:** PostgreSQL mein text clean karne ke liye `LOWER`, `UPPER`, `TRIM` jaise string functions hote hain. Dates ke liye `NOW()`, `DATE_TRUNC`, `EXTRACT` aur numbers ke liye `ROUND`, `CEIL`, `FLOOR`, `ABS` jaise built-in math functions use hote hain.

### 14. [Q6. SQL Query Execution Order (FROM to LIMIT)](../Backend/SQL/Answers/02%20-%20Querying%20and%20Aggregates/Q06%20-%20SQL%20Query%20Execution%20Order%20(FROM%20to%20LIMIT).md)
Even though we write `SELECT` first, SQL does not actually run `SELECT` first. The database starts with `FROM` and `JOIN` to gather the tables, then filters rows with `WHERE`, groups them with `GROUP BY`, and filters groups with `HAVING`. Only after that does it evaluate `SELECT`, sort with `ORDER BY`, and finally slice the result with `LIMIT` and `OFFSET`.

**Hindi Recall:** SQL mein hum `SELECT` sabse pehle likhte hain, par database usse pehle `FROM`, `JOIN`, `WHERE`, `GROUP BY` aur `HAVING` chalata hai. Iske baad `SELECT`, phir `ORDER BY`, aur sabse end mein `LIMIT/OFFSET` chalta hai—isi wajah se `WHERE` mein `SELECT` ka alias kaam nahi karta.

## 03 - Relationships and Constraints

### 15. [R1. Difference between Primary Key and Foreign Key](../Backend/SQL/Answers/03%20-%20Relationships%20and%20Constraints/R01%20-%20Difference%20between%20Primary%20Key%20and%20Foreign%20Key.md)
A Primary Key uniquely identifies each row in its own table—it must be unique and cannot be `NULL`. A Foreign Key is a column in one table that points to the Primary Key of another table to create a link between them. While a table can have only one Primary Key, it can have multiple Foreign Keys referencing different tables.

**Hindi Recall:** Primary Key kisi table ki har row ko uniquely identify karti hai—yeh duplicate ya `NULL` nahi ho sakti. Foreign Key ek table ko doosri table ki Primary Key se jodti hai taaki dono tables ke beech valid relationship bana rahe.

### 16. [R2. Constraints in SQL (UNIQUE, NOT NULL, CHECK, DEFAULT)](../Backend/SQL/Answers/03%20-%20Relationships%20and%20Constraints/R02%20-%20Constraints%20in%20SQL%20(UNIQUE%2C%20NOT%20NULL%2C%20CHECK%2C%20DEFAULT).md)
Constraints are rules we put on table columns so the database automatically blocks bad or incomplete data. `NOT NULL` ensures a column cannot be left empty, and `UNIQUE` prevents duplicate values. `CHECK` verifies that a value meets a specific condition, while `DEFAULT` fills in a fallback value if none is provided during `INSERT`.

**Hindi Recall:** Constraints woh rules hain jo galat data ko table mein save hone se rokte hain. `NOT NULL` khali value rokta hai, `UNIQUE` duplicate rokta hai, `CHECK` condition verify karta hai (jaise `price > 0`), aur `DEFAULT` value na dene par automatic default set kar deta hai.

### 17. [R3. Types of Relationships (1-to-1, 1-to-Many, Many-to-Many)](../Backend/SQL/Answers/03%20-%20Relationships%20and%20Constraints/R03%20-%20Types%20of%20Relationships%20(1-to-1%2C%201-to-Many%2C%20Many-to-Many).md)
Relational databases connect tables in three main ways. In a 1-to-1 relationship, one row in Table A matches at most one row in Table B (like a user and their passport). In 1-to-Many, one row in Table A links to many rows in Table B (like one user having many orders). In Many-to-Many, rows in both tables can link to many rows in the other, which requires a third junction table in between.

**Hindi Recall:** Database mein teen main relationships hote hain: 1-to-1 (ek user ka ek profile), 1-to-Many (ek user ke kai orders), aur Many-to-Many (students aur courses). Many-to-Many banane ke liye beech mein ek teesri junction table banani padti hai.

### 18. [R4. What is ON DELETE CASCADE vs SET NULL vs RESTRICT](../Backend/SQL/Answers/03%20-%20Relationships%20and%20Constraints/R04%20-%20What%20is%20ON%20DELETE%20CASCADE%20vs%20SET%20NULL%20vs%20RESTRICT.md)
These options tell PostgreSQL what to do with child rows when a referenced parent row is deleted. `ON DELETE CASCADE` automatically deletes all matching child rows too. `ON DELETE SET NULL` keeps the child rows but sets their Foreign Key column to `NULL`, while `ON DELETE RESTRICT` blocks the parent deletion completely if any child rows still exist.

**Hindi Recall:** Jab parent row delete hoti hai toh child rows ka kya hoga, yeh rules woh decide karte hain. `CASCADE` child rows ko bhi delete kar deta hai, `SET NULL` child rows ki Foreign Key ko `NULL` kar deta hai, aur `RESTRICT` parent ko delete hone hi nahi deta jab tak child rows maujood hain.

### 19. [R5. What is Normalization (1NF, 2NF, 3NF) and Denormalization](../Backend/SQL/Answers/03%20-%20Relationships%20and%20Constraints/R05%20-%20What%20is%20Normalization%20(1NF%2C%202NF%2C%203NF)%20and%20Denormalization.md)
Normalization is the process of organizing tables to reduce duplicate data and prevent update anomalies. 1NF means each cell holds a single atomic value, 2NF removes partial dependencies on a composite key, and 3NF removes transitive dependencies where non-key columns depend on other non-key columns. Denormalization is the opposite—intentionally adding some redundancy back to make read queries faster by avoiding joins.

**Hindi Recall:** Normalization ka matlab hai data ko clean tables mein baantna taaki duplicate data na rahe—1NF mein single values, 2NF mein full primary key dependency, aur 3NF mein non-key columns aapas mein depend nahi karte. Denormalization mein hum speed badhane ke liye jaan-boojhkar thoda duplicate data rakhte hain taaki joins kam lagein.

### 20. [R6. What is Self Join and when is it used](../Backend/SQL/Answers/03%20-%20Relationships%20and%20Constraints/R06%20-%20What%20is%20Self%20Join%20and%20when%20is%20it%20used.md)
A Self Join is when a table is joined with itself using two different table aliases. It is used when rows inside the same table have a relationship with other rows in that very same table. The classic example is an `employees` table where each employee has a `manager_id` that points to another employee's `id` in the same table.

**Hindi Recall:** Self Join tab hota hai jab ek hi table ko khud ke saath join kiya jaata hai, do alag aliases use karke. Yeh tab kaam aata hai jab ek hi table ki rows aapas mein linked hon—jaise `employees` table mein har employee ka `manager_id` kisi doosre employee ki `id` hota hai.

## 04 - Advanced SQL

### 21. [A1. SQL Joins Explained (INNER, LEFT, RIGHT, FULL, CROSS)](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A01%20-%20SQL%20Joins%20Explained%20(INNER%2C%20LEFT%2C%20RIGHT%2C%20FULL%2C%20CROSS).md)
Joins are used to combine rows from two or more tables based on a related column. `INNER JOIN` returns only the rows that match in both tables. `LEFT JOIN` returns all rows from the left table and matching rows from the right table, while `RIGHT JOIN` does the opposite. `FULL OUTER JOIN` keeps all rows from both tables with NULLs where there is no match, and `CROSS JOIN` pairs every row from the first table with every row from the second.

**Hindi Recall:** Joins do ya zyada tables ke data ko ek common column ke basis par jodne ke liye use hote hain.
`INNER JOIN` sirf matching data deta hai, `LEFT`/`RIGHT` ek table ka poora data rakhte hain, aur `FULL` dono ka.
`CROSS JOIN` har row ko doosri table ki har row se pair kar deta hai.

### 22. [A2. Difference between UNION and UNION ALL](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A02%20-%20Difference%20between%20UNION%20and%20UNION%20ALL.md)
Both `UNION` and `UNION ALL` combine the results of two or more `SELECT` queries vertically into one result set. The main difference is that `UNION` removes duplicate rows, while `UNION ALL` keeps every row including duplicates. Because `UNION` has to sort or hash rows to remove duplicates, `UNION ALL` is much faster. Always use `UNION ALL` unless you specifically need unique rows.

**Hindi Recall:** `UNION` aur `UNION ALL` dono do queries ke results ko upar-neeche combine karte hain.
`UNION` duplicate rows hata deta hai isliye thoda slow hota hai, jabki `UNION ALL` saari rows rakhta hai aur fast hota hai.
Agar duplicates ki problem nahi hai, toh hamesha `UNION ALL` use karna chahiye.

### 23. [A3. What are INTERSECT and EXCEPT in PostgreSQL](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A03%20-%20What%20are%20INTERSECT%20and%20EXCEPT%20in%20PostgreSQL.md)
`INTERSECT` and `EXCEPT` are set operators in PostgreSQL that compare the results of two `SELECT` queries. `INTERSECT` returns only the rows that appear in both queries. `EXCEPT` returns rows from the first query that are not present in the second query. Both remove duplicates by default, though you can add `ALL` to keep them.

**Hindi Recall:** `INTERSECT` do queries ke beech ka common data nikalta hai jo dono mein maujood ho.
`EXCEPT` pehli query ke woh records deta hai jo doosri query mein nahi hain.
By default dono duplicates hata dete hain, aur dono queries mein columns same hone chahiye.

### 24. [A4. What is a Subquery vs Correlated Subquery](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A04%20-%20What%20is%20a%20Subquery%20vs%20Correlated%20Subquery.md)
A regular subquery is a query nested inside another query that runs once, and its result is passed to the outer query. A correlated subquery depends on a column from the outer query, so it runs once for every row processed by the outer query. Because of that row-by-row execution, correlated subqueries can be slower on large tables. Often, you can rewrite them using `JOIN` or a CTE for better performance.

**Hindi Recall:** Normal subquery outer query se independent hoti hai aur sirf ek baar chalti hai.
Correlated subquery outer query ke column par depend karti hai aur har row ke liye baar-baar run hoti hai.
Bade data par correlated subquery slow ho sakti hai, isliye aksar `JOIN` ya CTE better option hota hai.

### 25. [A5. Difference between IN and EXISTS](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A05%20-%20Difference%20between%20IN%20and%20EXISTS.md)
Both `IN` and `EXISTS` check whether a record matches values from a subquery. `IN` compares a column value against a list of values returned by the subquery, while `EXISTS` simply checks if the subquery returns at least one row and stops immediately. `EXISTS` is usually faster when the subquery table is large, and it handles `NULL` values safely. For `NOT IN`, even a single `NULL` in the subquery makes the whole condition return no rows, whereas `NOT EXISTS` works properly.

**Hindi Recall:** `IN` subquery se aayi values ki list se value match karta hai, jabki `EXISTS` sirf check karta hai ki kam se kam ek row mili ya nahi.
`EXISTS` pehli match milte hi ruk jaata hai, isliye bade tables par fast hota hai.
`NOT IN` mein agar ek bhi `NULL` aa jaye toh result empty ho jaata hai, isliye `NOT EXISTS` zyada safe hai.

### 26. [A6. What is a CTE (WITH clause) and why use it](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A06%20-%20What%20is%20a%20CTE%20(WITH%20clause)%20and%20why%20use%20it.md)
A CTE, or Common Table Expression, is a temporary named result set defined using the `WITH` keyword at the start of a query. It only exists while that single query is running. We use CTEs to break complex queries into clean, readable steps instead of nesting multiple subqueries. You can also reference the same CTE multiple times in the main query.

**Hindi Recall:** CTE (`WITH` clause) ek temporary named result hota hai jo sirf ek query ke dauran exist karta hai.
Iska main fayda yeh hai ki complex nested subqueries ko simple, readable steps mein tod sakte hain.
Code clean aur debug karna aasaan ho jaata hai, aur yeh view ya temp table ki tarah store nahi hota.

### 27. [A7. What is a Recursive CTE (Hierarchy Queries)](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A07%20-%20What%20is%20a%20Recursive%20CTE%20(Hierarchy%20Queries).md)
A Recursive CTE is a CTE that calls itself repeatedly to process hierarchical or tree-structured data, like an org chart or category tree. It has two parts connected by `UNION ALL`: an anchor query that picks the starting rows, and a recursive query that joins back to the CTE to fetch the next level. PostgreSQL keeps running the recursive part until no new rows are returned.

**Hindi Recall:** Recursive CTE ek aisi CTE hoti hai jo khud ko baar-baar call karti hai, jaise manager-employee hierarchy ya folder tree nikalne ke liye.
Ismein do parts hote hain: ek anchor query (starting point) aur ek recursive query jo agle level ka data laati hai.
Yeh tab tak chalti hai jab tak naye rows milna band na ho jayein.

### 28. [A8. What is UPSERT (INSERT ON CONFLICT) in PostgreSQL](../Backend/SQL/Answers/04%20-%20Advanced%20SQL/A08%20-%20What%20is%20UPSERT%20(INSERT%20ON%20CONFLICT)%20in%20PostgreSQL.md)
UPSERT stands for "update or insert," and in PostgreSQL it is done using `INSERT ... ON CONFLICT`. When you insert a row that violates a unique constraint or primary key, instead of throwing an error, PostgreSQL lets you handle it cleanly. You can either update the existing row with `DO UPDATE` or skip the insert silently with `DO NOTHING`. Inside `DO UPDATE`, the special `EXCLUDED` table holds the new values you tried to insert.

**Hindi Recall:** UPSERT ka matlab hai "insert karo, aur agar duplicate key mile toh update kar do".
PostgreSQL mein yeh `INSERT ... ON CONFLICT` se hota hai, jisse duplicate error nahi aata.
`DO UPDATE` mein `EXCLUDED` keyword nayi value ko represent karta hai, aur `DO NOTHING` se row skip ho jaati hai.

## 05 - Window Functions

### 29. [W1. What are Window Functions and how do they differ from GROUP BY](../Backend/SQL/Answers/05%20-%20Window%20Functions/W01%20-%20What%20are%20Window%20Functions%20and%20how%20do%20they%20differ%20from%20GROUP%20BY.md)
A window function performs a calculation across a set of rows related to the current row using the `OVER()` clause. Unlike `GROUP BY`, which collapses multiple rows into one summary row per group, a window function keeps all original rows intact. It simply adds the calculated value—like a rank, total, or average—to each row. This makes it easy to show both individual details and group totals in the same query.

**Hindi Recall:** Window function `OVER()` clause ke saath current row se jude rows par calculation karta hai.
`GROUP BY` saari rows ko collapse karke ek summary row banata hai, jabki window function har row ko waise hi rakhta hai aur bas ek naya column add kar deta hai.
Isse aap ek hi query mein individual row data aur group summary dono dekh sakte hain.

### 30. [W2. Difference between ROW_NUMBER, RANK and DENSE_RANK](../Backend/SQL/Answers/05%20-%20Window%20Functions/W02%20-%20Difference%20between%20ROW_NUMBER%2C%20RANK%20and%20DENSE_RANK.md)
All three are ranking window functions that assign a number to each row based on an `ORDER BY` clause, and they only differ when there are ties. `ROW_NUMBER()` gives every row a unique sequential number (1, 2, 3, 4) even if values are equal. `RANK()` gives tied rows the same rank but leaves gaps after ties (1, 2, 2, 4). `DENSE_RANK()` also gives tied rows the same rank, but without any gaps (1, 2, 2, 3).

**Hindi Recall:** Teeno ranking functions hain aur inka farq sirf tab dikhta hai jab values same (tie) hon.
`ROW_NUMBER()` har row ko alag number deta hai (1,2,3,4), `RANK()` tie par same rank dekar agla number skip karta hai (1,2,2,4), aur `DENSE_RANK()` bina gap ke rank deta hai (1,2,2,3).
Top-N per category nikalne ke liye yeh sabse zyada use hote hain.

### 31. [W3. What is NTILE in SQL](../Backend/SQL/Answers/05%20-%20Window%20Functions/W03%20-%20What%20is%20NTILE%20in%20SQL.md)
`NTILE(n)` is a window function that divides an ordered set of rows into `n` roughly equal buckets or groups, and returns the bucket number (from 1 to `n`) for each row. For example, `NTILE(4)` splits data into quartiles (4 groups), and `NTILE(100)` splits it into percentiles. If the total number of rows does not divide evenly by `n`, the extra rows are placed one by one into the earlier buckets.

**Hindi Recall:** `NTILE(n)` ordered rows ko `n` barabar hisson (buckets) mein baant kar har row ko 1 se `n` ke beech bucket number deta hai.
Jaise `NTILE(4)` data ko 4 quartiles mein divide karta hai (top 25%, next 25%, etc.).
Agar rows evenly divide na hon, toh shuru ke buckets mein 1 extra row aa jaati hai.

### 32. [W4. How do LAG and LEAD work](../Backend/SQL/Answers/05%20-%20Window%20Functions/W04%20-%20How%20do%20LAG%20and%20LEAD%20work.md)
`LAG()` and `LEAD()` are window functions that let you read a value from another row without doing a self-join. `LAG()` looks backward to a previous row (by default, 1 row before), while `LEAD()` looks forward to a following row (by default, 1 row ahead). They are very useful for comparing today's value with yesterday's, or calculating month-over-month growth. You can also pass an offset and a default value when no previous or next row exists.

**Hindi Recall:** `LAG()` aur `LEAD()` bina self-join lagaye pichli ya agli row ki value padhne ke kaam aate hain.
`LAG()` pichli row ki value laata hai aur `LEAD()` agli row ki, jo growth ya difference nikalne mein kaam aata hai.
Agar pichli ya agli row na ho toh by default `NULL` milta hai, jise aap default value se replace kar sakte hain.

### 33. [W5. How do FIRST_VALUE and LAST_VALUE work](../Backend/SQL/Answers/05%20-%20Window%20Functions/W05%20-%20How%20do%20FIRST_VALUE%20and%20LAST_VALUE%20work.md)
`FIRST_VALUE()` returns the first value in an ordered window frame, and `LAST_VALUE()` returns the last value in that frame. `FIRST_VALUE()` works as expected out of the box, but `LAST_VALUE()` has a famous gotcha: by default, SQL's window frame ends at the `CURRENT ROW`, not the end of the partition. So without specifying `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, `LAST_VALUE()` just returns the current row's value.

**Hindi Recall:** `FIRST_VALUE()` window ki pehli value deta hai aur `LAST_VALUE()` aakhri value deta hai.
`LAST_VALUE()` mein ek common trap hota hai: default frame `CURRENT ROW` tak hi hota hai, isliye woh current row ki value de deta hai.
Asli last value ke liye `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` likhna zaroori hai.

### 34. [W6. How to calculate Running Total and Moving Average](../Backend/SQL/Answers/05%20-%20Window%20Functions/W06%20-%20How%20to%20calculate%20Running%20Total%20and%20Moving%20Average.md)
You can calculate both a running total and a moving average using window functions with `SUM()` or `AVG()` and an `ORDER BY` inside `OVER()`. For a running total, `SUM(amount) OVER (ORDER BY date)` automatically adds up rows from the start up to the current row. For a moving average—like a 7-day average—you add a window frame such as `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`. You can also add `PARTITION BY` to reset the calculation per user or category.

**Hindi Recall:** Running total nikalne ke liye `SUM(col) OVER (ORDER BY date)` use karte hain, jo shuru se current row tak add karta jaata hai.
Moving average (jaise last 3 din ka average) ke liye `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` frame lagate hain.
Agar har user ya category ka alag running total chahiye, toh `OVER()` mein `PARTITION BY` add kar dete hain.

## 06 - Transactions and Concurrency

### 35. [T1. What is ACID in Databases](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T01%20-%20What%20is%20ACID%20in%20Databases.md)
ACID stands for Atomicity, Consistency, Isolation, and Durability. These four properties make sure database transactions stay reliable even when errors or crashes happen. Atomicity means all-or-nothing, Consistency keeps data valid, Isolation keeps concurrent transactions separate, and Durability saves committed data permanently.

**Hindi Recall:** ACID ka matlab hai ki database transaction safe aur reliable rahe.
Ya toh poora kaam hoga ya kuch bhi nahi (Atomicity), data valid rahega (Consistency),
do transactions aapas mein takrayenge nahi (Isolation), aur commit ke baad data safe rahega (Durability).

### 36. [T2. How do BEGIN, COMMIT, ROLLBACK and SAVEPOINT work](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T02%20-%20How%20do%20BEGIN%2C%20COMMIT%2C%20ROLLBACK%20and%20SAVEPOINT%20work.md)
`BEGIN` starts a transaction block so multiple SQL statements run as one unit. `COMMIT` saves all changes permanently to the database. `ROLLBACK` cancels all changes since `BEGIN` if something goes wrong, while `SAVEPOINT` lets you undo only part of a transaction back to a named checkpoint.

**Hindi Recall:** `BEGIN` se transaction start hota hai aur `COMMIT` se changes permanently save hote hain.
Galti hone par `ROLLBACK` poora transaction undo kar deta hai.
Agar sirf kuch steps undo karne ho toh `SAVEPOINT` bana kar wahan tak rollback kar sakte hain.

### 37. [T3. What is MVCC in PostgreSQL](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T03%20-%20What%20is%20MVCC%20in%20PostgreSQL.md)
MVCC stands for Multi-Version Concurrency Control, which is how PostgreSQL handles multiple users reading and writing at the same time. Instead of overwriting a row in place, PostgreSQL keeps old and new versions of the row. This means readers never block writers, and writers never block readers.

**Hindi Recall:** MVCC ka matlab hai har row ke multiple versions rakhna taaki concurrent users ek dusre ko block na karein.
Jab koi row update hoti hai toh purana version delete nahi hota, naya version banta hai.
Isse readers aur writers bina ruke saath mein kaam kar paate hain.

### 38. [T4. What are Transaction Isolation Levels](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T04%20-%20What%20are%20Transaction%20Isolation%20Levels.md)
Isolation levels control how much a transaction can see changes made by other concurrent transactions. SQL defines four levels: Read Uncommitted, Read Committed, Repeatable Read, and Serializable. Higher isolation prevents more concurrency bugs like dirty reads or phantom reads, but can reduce concurrency or require retries.

**Hindi Recall:** Isolation levels decide karte hain ki ek transaction ko dusre concurrent transactions ke changes kab dikhenge.
PostgreSQL mein default **Read Committed** hota hai, jo sirf committed data dikhata hai.
Zyada strictness chahiye toh **Repeatable Read** ya **Serializable** use kar sakte hain.

### 39. [T5. What are Locks and Row-Level Locking (FOR UPDATE)](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T05%20-%20What%20are%20Locks%20and%20Row-Level%20Locking%20(FOR%20UPDATE).md)
Locks prevent two transactions from modifying the same data at the exact same time and causing corruption. PostgreSQL uses table-level and row-level locks automatically for writes. When you want to read a row and safely update it later in the same transaction, you use `SELECT ... FOR UPDATE` to lock that row early.

**Hindi Recall:** Locking ka kaam hai concurrent writes ko control karna taaki data galat na ho.
`SELECT ... FOR UPDATE` use karke hum kisi row ko pehle hi lock kar sakte hain update karne se pehle.
Queue systems mein `SKIP LOCKED` bahut useful hota hai taaki workers ek hi job na utha lein.

### 40. [T6. What is a Deadlock and how do you prevent it](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T06%20-%20What%20is%20a%20Deadlock%20and%20how%20do%20you%20prevent%20it.md)
A deadlock happens when two transactions wait for each other to release locks, so neither can move forward. For example, Transaction A locks Row 1 and wants Row 2, while Transaction B locks Row 2 and wants Row 1. PostgreSQL detects this automatically after a short timeout and aborts one transaction so the other can finish.

**Hindi Recall:** Deadlock tab hota hai jab do transactions ek dusre ke lock chhodne ka wait karte reh jaate hain.
PostgreSQL khud deadlock detect karke ek transaction ko rollback kar deta hai.
Isse bachne ke liye hamesha rows ko same order mein lock karein aur transactions chhote rakhein.

### 41. [T7. Difference between Optimistic and Pessimistic Locking](../Backend/SQL/Answers/06%20-%20Transactions%20and%20Concurrency/T07%20-%20Difference%20between%20Optimistic%20and%20Pessimistic%20Locking.md)
Pessimistic locking assumes conflicts will happen, so it locks the row upfront using `FOR UPDATE` until the transaction finishes. Optimistic locking assumes conflicts are rare, so it does not lock the row; instead, it checks a version number or timestamp when saving. If someone else changed the row in between, the update affects zero rows and the app retries.

**Hindi Recall:** Pessimistic locking mein hum maan ke chalte hain ki conflict hoga, isliye `FOR UPDATE` se row lock kar dete hain.
Optimistic locking mein lock nahi lagate, balki update karte waqt `version` column check karte hain.
High conflict wale cases (jaise payment) mein pessimistic, aur normal web forms mein optimistic use hota hai.

## 07 - Performance and Indexing

### 42. [P1. What is an Index and how does B-Tree Index work](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P01%20-%20What%20is%20an%20Index%20and%20how%20does%20B-Tree%20Index%20work.md)
An index is a separate lookup structure that helps the database find rows fast without scanning the whole table, just like the index at the back of a book. B-Tree is the default index type in PostgreSQL and stores keys in a balanced, sorted tree structure. Because it is sorted, B-Tree works great for equality (`=`), range queries (`<`, `>`, `BETWEEN`), and `ORDER BY`.

**Hindi Recall:** Index ek kitab ke index jaisa hota hai jo database ko bina poori table scan kiye row dhundhne mein madad karta hai.
PostgreSQL mein default **B-Tree** index hota hai jo data ko sorted tree mein rakhta hai.
Yeh `=`, range queries aur sorting ko bahut fast bana deta hai, par writes thode slow hote hain.

### 43. [P2. Composite, Partial and Expression Indexes in PostgreSQL](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P02%20-%20Composite%2C%20Partial%20and%20Expression%20Indexes%20in%20PostgreSQL.md)
A composite index covers multiple columns together and follows the leftmost-prefix rule, meaning column order matters. A partial index only indexes rows matching a `WHERE` condition, making it much smaller and faster. An expression index stores the result of a function or expression, like `LOWER(email)`, so queries using that exact expression can use the index.

**Hindi Recall:** **Composite index** ek se zyada columns par banta hai aur usme column order bahut zaroori hota hai.
**Partial index** sirf `WHERE` condition wali rows ko index karta hai, jisse index chhota aur fast rehta hai.
**Expression index** tab kaam aata hai jab query mein `LOWER(email)` jaise functions use ho rahe hon.

### 44. [P3. Specialized Indexes (GIN, GiST, BRIN, Hash)](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P03%20-%20Specialized%20Indexes%20(GIN%2C%20GiST%2C%20BRIN%2C%20Hash).md)
Besides B-Tree, PostgreSQL provides specialized indexes for specific data types and workloads. GIN is used for composite values like JSONB, arrays, and full-text search. GiST is used for geometric, spatial (PostGIS), and range types. BRIN stores min/max summaries per block for huge append-only tables, and Hash only supports fast equality (`=`) checks.

**Hindi Recall:** B-Tree ke alawa PostgreSQL mein special kaam ke liye alag indexes hote hain.
**GIN** `JSONB`, arrays aur full-text search ke liye, **GiST** geo/location aur range data ke liye use hota hai.
**BRIN** bahut badi time-series tables ke liye chhota index banata hai, aur **Hash** sirf `=` ke liye hota hai.

### 45. [P4. Difference between EXPLAIN and EXPLAIN ANALYZE](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P04%20-%20Difference%20between%20EXPLAIN%20and%20EXPLAIN%20ANALYZE.md)
`EXPLAIN` shows the query execution plan that PostgreSQL's planner *estimates* it will use, without actually running the query. `EXPLAIN ANALYZE` actually *runs* the query and shows both the estimated plan and the real execution times and row counts. Because `EXPLAIN ANALYZE` executes the query, you should wrap `INSERT`, `UPDATE`, or `DELETE` in a `BEGIN ... ROLLBACK` block when testing.

**Hindi Recall:** `EXPLAIN` query ko bina chalaye sirf uska estimated execution plan dikhata hai.
`EXPLAIN ANALYZE` query ko sach mein run karta hai aur real time aur actual row count batata hai.
Agar `UPDATE` ya `DELETE` par `EXPLAIN ANALYZE` chalana ho toh `BEGIN` aur `ROLLBACK` ke andar chalayein.

### 46. [P5. Sequential Scan vs Index Scan vs Index Only Scan](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P05%20-%20Sequential%20Scan%20vs%20Index%20Scan%20vs%20Index%20Only%20Scan.md)
A Sequential Scan reads every page of the table from start to finish, which is fast for small tables or when fetching most of the rows. An Index Scan uses the index to find matching row locations and then fetches the full rows from the table heap. An Index Only Scan reads everything it needs directly from the index without touching the table heap at all, making it the fastest.

**Hindi Recall:** **Sequential Scan** poori table ko shuru se end tak padhta hai, jo chhoti tables ke liye theek hai.
**Index Scan** index se row ka address nikal kar table se baaki data lata hai.
**Index Only Scan** sabse fast hai kyunki saara data seedha index se hi mil jaata hai, table kholni nahi padti.

### 47. [P6. What are VACUUM, ANALYZE and Autovacuum in PostgreSQL](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P06%20-%20What%20are%20VACUUM%2C%20ANALYZE%20and%20Autovacuum%20in%20PostgreSQL.md)
Because of MVCC, `UPDATE` and `DELETE` leave behind dead row versions in PostgreSQL. `VACUUM` cleans up those dead rows so their space can be reused, and updates the visibility map. `ANALYZE` collects statistics about table data so the query planner can pick fast plans. `Autovacuum` is a background process that runs both automatically so your database stays healthy.

**Hindi Recall:** MVCC ki wajah se `UPDATE` aur `DELETE` ke baad purani dead rows bach jaati hain, jinhe `VACUUM` saaf karta hai.
`ANALYZE` table ke statistics update karta hai taaki query planner sahi aur fast plan choose kare.
**Autovacuum** background mein yeh dono kaam apne aap karta rehta hai.

### 48. [P7. How to optimize slow SQL queries](../Backend/SQL/Answers/07%20-%20Performance%20and%20Indexing/P07%20-%20How%20to%20optimize%20slow%20SQL%20queries.md)
First, measure the query with `EXPLAIN (ANALYZE, BUFFERS)` to see where time is actually spent, such as a Sequential Scan on a large table. Next, add the right B-Tree, composite, or partial index for the `WHERE`, `JOIN`, and `ORDER BY` columns. Also avoid `SELECT *`, fix N+1 query loops in app code, and use keyset pagination instead of large `OFFSET`.

**Hindi Recall:** Slow query fix karne ke liye sabse pehle `EXPLAIN ANALYZE` se bottleneck dekhein.
Sahi index lagayein, `SELECT *` aur function-wrapped `WHERE` conditions se bachein.
N+1 queries ko `JOIN` se replace karein aur bade `OFFSET` ki jagah keyset pagination use karein.

## 08 - JSON and Modern Features

### 49. [J1. Difference between JSON and JSONB in PostgreSQL](../Backend/SQL/Answers/08%20-%20JSON%20and%20Modern%20Features/J01%20-%20Difference%20between%20JSON%20and%20JSONB%20in%20PostgreSQL.md)
PostgreSQL has two data types for storing JSON data: `JSON` and `JSONB`. `JSON` stores the exact text you insert, so it is fast to write but slow to query because PostgreSQL must parse it every time. `JSONB` stores data in a binary format, which takes slightly more time to write but is much faster to query and supports indexing. In most production apps, `JSONB` is the recommended choice.

**Hindi Recall:** `JSON` data ko exact text ke roop me save karta hai, isliye insert fast hota hai par search slow.
`JSONB` data ko binary format me save karta hai, jisse reading bahut fast hoti hai aur index bhi lagta hai.
Real projects me lagbhag hamesha `JSONB` use kiya jata hai.

### 50. [J2. How to query and index JSONB data](../Backend/SQL/Answers/08%20-%20JSON%20and%20Modern%20Features/J02%20-%20How%20to%20query%20and%20index%20JSONB%20data.md)
You can query `JSONB` columns using special operators like `->`, `->>`, and `@>`. The `->` operator returns a JSON object, while `->>` returns the value as plain text, and `@>` checks if one JSON contains another. To make `JSONB` queries fast, you create a GIN index on the column, which speeds up containment and key-existence checks.

**Hindi Recall:** `JSONB` query karne ke liye `->` (JSON output), `->>` (text output), aur `@>` (contains check) use karte hain.
Fast search ke liye `JSONB` column par `GIN` index banaya jata hai.
Agar sirf ek fixed key par filter karna ho, to us expression par B-tree index bhi bana sakte hain.

### 51. [J3. Arrays in PostgreSQL (and when to use them)](../Backend/SQL/Answers/08%20-%20JSON%20and%20Modern%20Features/J03%20-%20Arrays%20in%20PostgreSQL%20(and%20when%20to%20use%20them).md)
PostgreSQL lets any column store an array of values, like `TEXT[]` or `INT[]`, right inside a single row. You can query arrays using `ANY`, `ALL`, or containment operators like `@>`, and even index them with a GIN index. Arrays are great for small, simple lists like tags or phone numbers where you don't need extra metadata per item. If items need their own attributes or foreign keys, a separate join table is better.

**Hindi Recall:** PostgreSQL me aap ek hi column me multiple values list ki tarah store kar sakte hain, jaise `TEXT[]`.
Chhoti lists jaise tags ya categories ke liye array best hai, aur ispar `GIN` index bhi lagta hai.
Agar har item ki extra details ya foreign key chahiye, to alag table banana better hota hai.

### 52. [J4. ENUM and UUID in PostgreSQL](../Backend/SQL/Answers/08%20-%20JSON%20and%20Modern%20Features/J04%20-%20ENUM%20and%20UUID%20in%20PostgreSQL.md)
An `ENUM` is a custom data type with a fixed list of allowed values, like order statuses (`pending`, `paid`, `shipped`). It prevents invalid values and uses very little storage space. A `UUID` is a 128-bit universally unique identifier used as a primary key when you want globally unique IDs without a central counter, such as in distributed systems.

**Hindi Recall:** `ENUM` ek fixed list hoti hai allowed values ki, jisse galat data insert nahi ho pata aur space kam lagta hai.
`UUID` ek 128-bit unique ID hai jo distributed systems me primary key ke liye use hoti hai taaki IDs clash na karein.
PostgreSQL 13+ me `gen_random_uuid()` built-in milta hai.

### 53. [J5. What are Generated Columns in PostgreSQL](../Backend/SQL/Answers/08%20-%20JSON%20and%20Modern%20Features/J05%20-%20What%20are%20Generated%20Columns%20in%20PostgreSQL.md)
A generated column is a column whose value is automatically computed from other columns in the same row, similar to a formula in Excel. Whenever you insert or update a row, PostgreSQL calculates and updates the generated column for you. Currently, PostgreSQL supports `STORED` generated columns, which save the computed result on disk so you can index and query it quickly.

**Hindi Recall:** Generated column ki value same row ke dusre columns se automatically calculate hoti hai, jaise Excel formula.
Jab bhi row insert ya update hoti hai, PostgreSQL iski value khud update kar deta hai.
`STORED` hone ki wajah se aap ispar index bhi laga sakte hain aur trigger likhne ki zaroorat nahi padti.

## 09 - Database Objects

### 54. [O1. What is a View vs Materialized View](../Backend/SQL/Answers/09%20-%20Database%20Objects/O01%20-%20What%20is%20a%20View%20vs%20Materialized%20View.md)
A regular View is just a saved SQL query—it stores no data of its own and runs the underlying query every time you select from it. A Materialized View actually stores the query result physically on disk, so reading from it is super fast. However, a Materialized View's data can become stale, so you have to refresh it manually or on a schedule.

**Hindi Recall:** Normal `View` ek saved query hai jo har baar run hoti hai, isliye data hamesha fresh milta hai par slow ho sakta hai.
`Materialized View` query ka result disk par save kar leta hai, jisse read bahut fast hota hai par refresh karna padta hai.
Dashboards aur heavy reports ke liye Materialized View best hota hai.

### 55. [O2. Difference between Function and Stored Procedure in PostgreSQL](../Backend/SQL/Answers/09%20-%20Database%20Objects/O02%20-%20Difference%20between%20Function%20and%20Stored%20Procedure%20in%20PostgreSQL.md)
A Function in PostgreSQL always runs inside a single transaction, can return a value or table, and can be called directly inside a `SELECT` statement. A Stored Procedure (added in PostgreSQL 11) is called using `CALL`, does not return a result set directly like a query, and most importantly, can manage transactions itself using `COMMIT` and `ROLLBACK`.

**Hindi Recall:** `Function` ko `SELECT` query me call kar sakte hain aur ye value return karta hai, par iske andar `COMMIT` ya `ROLLBACK` nahi kar sakte.
`Stored Procedure` ko `CALL` se chalate hain aur ye transaction control (`COMMIT`/`ROLLBACK`) kar sakta hai.
Batch jobs ya multi-step data cleanup ke liye Procedure use karte hain.

### 56. [O3. What are Triggers and when to use them](../Backend/SQL/Answers/09%20-%20Database%20Objects/O03%20-%20What%20are%20Triggers%20and%20when%20to%20use%20them.md)
A Trigger is a special function that PostgreSQL runs automatically whenever an `INSERT`, `UPDATE`, `DELETE`, or `TRUNCATE` happens on a table. You can set it to run `BEFORE` or `AFTER` the change, either once per row or once per statement. Triggers are commonly used for audit logging, auto-updating timestamps, or enforcing complex business rules.

**Hindi Recall:** Trigger ek automatic action hai jo table par `INSERT`, `UPDATE`, ya `DELETE` hone par khud chal jata hai.
Ye audit logs banane, `updated_at` timestamp set karne, ya complex validation ke kaam aata hai.
Trigger me zyada heavy logic nahi rakhna chahiye kyunki usse write speed slow ho jati hai.

### 57. [O4. What are Sequences and SERIAL vs IDENTITY](../Backend/SQL/Answers/09%20-%20Database%20Objects/O04%20-%20What%20are%20Sequences%20and%20SERIAL%20vs%20IDENTITY.md)
A Sequence is a database object that generates unique, auto-incrementing numbers safely even when many users insert rows at the same time. `SERIAL` is PostgreSQL's older shorthand that creates a sequence and links it as a column default. `GENERATED AS IDENTITY` is the newer SQL-standard way introduced in PostgreSQL 10, and it is recommended because it prevents accidental manual inserts and handles permissions cleaner.

**Hindi Recall:** Sequence ek counter object hai jo multiple users ke ek saath insert karne par bhi unique numbers deta hai.
`SERIAL` purana PostgreSQL shortcut hai, jabki `GENERATED AS IDENTITY` naya SQL-standard tarika hai.
Naye projects me `IDENTITY` use karna better hai kyunki isme permissions aur accidental ID conflicts ki dikkat nahi hoti.

### 58. [O5. What are Rules vs Triggers in PostgreSQL](../Backend/SQL/Answers/09%20-%20Database%20Objects/O05%20-%20What%20are%20Rules%20vs%20Triggers%20in%20PostgreSQL.md)
Both Rules and Triggers react to SQL commands on a table, but they work very differently. A Rule rewrites the SQL query tree *before* execution, replacing or adding queries, whereas a Trigger runs a function *during* execution for each affected row or statement. In modern PostgreSQL, Triggers are almost always preferred because Rules are hard to debug and behave surprisingly with multi-row operations or CTEs.

**Hindi Recall:** `Rule` query run hone se pehle hi SQL query ko rewrite kar deta hai, jabki `Trigger` execution ke dauran row-by-row ya statement par function chalata hai.
PostgreSQL internally Views banane ke liye Rules use karta hai, par developers ke liye Rules debug karna mushkil hota hai.
Real projects me hamesha Triggers use karne chahiye, Rules nahi.

## 10 - Large Scale Features

### 59. [L1. What is Table Partitioning in PostgreSQL](../Backend/SQL/Answers/10%20-%20Large%20Scale%20Features/L01%20-%20What%20is%20Table%20Partitioning%20in%20PostgreSQL.md)
Table Partitioning splits one huge logical table into smaller physical child tables—called partitions—based on a column like date or region. You still query the parent table normally, and PostgreSQL automatically skips partitions that don't match your `WHERE` clause (partition pruning). This keeps indexes smaller, queries faster, and makes deleting old data instant with `DROP TABLE` instead of slow `DELETE`.

**Hindi Recall:** Table Partitioning ek bade table ko chhote-chhote physical tables me tod deta hai, jaise month-wise ya region-wise.
Query karte waqt PostgreSQL sirf kaam ke partitions scan karta hai (partition pruning), jisse speed badhti hai.
Purana data delete karne ke liye `DELETE` ki jagah seedha purana partition `DROP` kar sakte hain.

### 60. [L2. Table Inheritance and Parallel Queries](../Backend/SQL/Answers/10%20-%20Large%20Scale%20Features/L02%20-%20Table%20Inheritance%20and%20Parallel%20Queries.md)
Table Inheritance lets a child table inherit all columns from a parent table using `INHERITS`, so querying the parent also returns child rows. While it was PostgreSQL's old way to do partitioning, declarative `PARTITION BY` is now strongly preferred. Parallel Queries allow PostgreSQL to use multiple CPU worker processes at the same time to scan, join, or aggregate large tables much faster.

**Hindi Recall:** `Table Inheritance` me child table parent ke columns inherit karta hai, par ab partitioning ke liye iski jagah `PARTITION BY` use hota hai.
`Parallel Queries` me PostgreSQL ek badi query ko fast chalane ke liye multiple CPU workers ek saath use karta hai.
`EXPLAIN` me `Parallel Seq Scan` ya `Gather` dikhne ka matlab query parallel chal rahi hai.

### 61. [L3. What is PgBouncer and why is it used](../Backend/SQL/Answers/10%20-%20Large%20Scale%20Features/L03%20-%20What%20is%20PgBouncer%20and%20why%20is%20it%20used.md)
PostgreSQL creates a separate OS process for every client connection, which uses significant RAM and CPU if thousands of clients connect at once. PgBouncer is a lightweight connection pooler that sits between your application and PostgreSQL. It keeps a small pool of reusable database connections open and shares them across thousands of short-lived app requests.

**Hindi Recall:** PostgreSQL har connection ke liye ek alag OS process banata hai, isliye zyada connections par RAM aur CPU full ho jata hai.
`PgBouncer` ek connection pooler hai jo app aur DB ke beech baithkar kam DB connections ko thousands of requests me share karta hai.
Zyadatar apps me `transaction` pool mode use hota hai kyunki wo best scalability deta hai.

### 62. [L4. What is WAL (Write-Ahead Logging) in PostgreSQL](../Backend/SQL/Answers/10%20-%20Large%20Scale%20Features/L04%20-%20What%20is%20WAL%20(Write-Ahead%20Logging)%20in%20PostgreSQL.md)
WAL, or Write-Ahead Logging, is PostgreSQL's safety mechanism that guarantees data durability and crash recovery. Before any change is written to the actual table data files on disk, PostgreSQL first writes a record of that change to the sequential WAL log. If the server crashes, PostgreSQL replays the WAL on restart to recover committed data and keep the database consistent.

**Hindi Recall:** `WAL` (Write-Ahead Logging) ka matlab hai ki actual table files update karne se pehle har change ek log file me likha jata hai.
Agar server crash ho jaye, to restart par PostgreSQL WAL ko replay karke committed data wapas le aata hai.
WAL ki wajah se writes fast hoti hain aur replication aur Point-in-Time Recovery bhi possible hota hai.

### 63. [L5. What is Replication (Streaming vs Logical)](../Backend/SQL/Answers/10%20-%20Large%20Scale%20Features/L05%20-%20What%20is%20Replication%20(Streaming%20vs%20Logical).md)
Replication copies data from a primary PostgreSQL server to one or more replica servers for high availability and read scaling. **Streaming Replication** copies the entire database cluster byte-for-byte using WAL records, so the replica is an exact read-only copy. **Logical Replication** uses a publish/subscribe model to replicate specific tables or rows, even across different PostgreSQL versions.

**Hindi Recall:** `Streaming Replication` poore database cluster ki exact byte-by-byte copy banata hai WAL ke through — failover aur read replicas ke liye best hai.
`Logical Replication` publish/subscribe model se sirf selected tables copy karta hai aur alag PostgreSQL versions me bhi kaam karta hai.
Fast speed ke liye async aur zero data loss ke liye sync replication use karte hain.

### 64. [L6. Backup, Restore and PITR (pg_dump, pg_restore)](../Backend/SQL/Answers/10%20-%20Large%20Scale%20Features/L06%20-%20Backup%2C%20Restore%20and%20PITR%20(pg_dump%2C%20pg_restore).md)
PostgreSQL has two main backup approaches: logical backups and physical backups. `pg_dump` creates a logical backup of a single database as SQL or a custom compressed file, and `pg_restore` restores it—great for migrations or smaller databases. For large production databases, **PITR** (Point-in-Time Recovery) combines a physical base backup (`pg_basebackup`) with archived WAL files so you can restore to any exact second, like right before an accidental `DROP TABLE`.

**Hindi Recall:** `pg_dump` aur `pg_restore` logical backup ke liye hain — chhote databases aur version migration ke liye best.
Bade production systems me `PITR` use hota hai jisme `pg_basebackup` aur WAL archives milakar database ko kisi bhi exact second par restore kar sakte hain.
Jaise agar galti se table drop ho jaye, to PITR se usse 1 second pehle ka state wapas la sakte hain.

## 11 - Security

### 65. [S1. Users, Roles and Permissions (GRANT and REVOKE)](../Backend/SQL/Answers/11%20-%20Security/S01%20-%20Users%2C%20Roles%20and%20Permissions%20(GRANT%20and%20REVOKE).md)
In PostgreSQL, both users and groups are managed as roles. A role that can log in is usually called a user, and a role without login acts like a permission group. We use `GRANT` to give permissions like `SELECT` or `INSERT` on tables, and `REVOKE` to take them away.

**Hindi Recall:** PostgreSQL mein users aur groups dono ko roles bolte hain. `GRANT` se table ya database ki permission dete hain, aur `REVOKE` se permission wapas lete hain.

### 66. [S2. What is Row-Level Security (RLS) in PostgreSQL](../Backend/SQL/Answers/11%20-%20Security/S02%20-%20What%20is%20Row-Level%20Security%20(RLS)%20in%20PostgreSQL.md)
Row-Level Security, or RLS, restricts which rows a user can see or modify in a table. Even if a user has `SELECT` permission on the table, PostgreSQL checks a policy for each row before returning it. It is very useful in multi-tenant apps so one customer can never read another customer's data.

**Hindi Recall:** Row-Level Security (RLS) table ke andar har row par access control lagata hai. Isse user sirf wahi rows dekh ya edit kar sakta hai jo uski policy se match hoti hain, jaise multi-tenant apps mein apna data.

### 67. [S3. How to prevent SQL Injection](../Backend/SQL/Answers/11%20-%20Security/S03%20-%20How%20to%20prevent%20SQL%20Injection.md)
SQL injection happens when untrusted user input is concatenated directly into a SQL query string, allowing attackers to change the query logic. The best way to prevent it is using parameterized queries, where SQL code and user data are sent separately. We should also validate inputs and use least-privilege database accounts.

**Hindi Recall:** SQL Injection tab hota hai jab user input ko seedha SQL string mein joda jata hai. Isse bachne ke liye hamesha parameterized queries (`$1, $2`) use karein aur input validate karein.

### 68. [S4. Securing PostgreSQL Connections (SSL, Least Privilege)](../Backend/SQL/Answers/11%20-%20Security/S04%20-%20Securing%20PostgreSQL%20Connections%20(SSL%2C%20Least%20Privilege).md)
To secure PostgreSQL connections, we encrypt traffic in transit using SSL/TLS so passwords and data cannot be sniffed on the network. We also follow least privilege, meaning the application connects with a restricted role that only has permissions it actually needs. Finally, we restrict which IP addresses can connect using `pg_hba.conf` and firewalls.

**Hindi Recall:** PostgreSQL connection ko secure karne ke liye SSL encryption on rakhein taaki data safe rahe. App ko kabhi superuser se connect na karein, sirf zaroori permissions wala user dein aur `pg_hba.conf` se IP restrict karein.

## 12 - Node.js Integration

### 69. [N1. How to connect Node.js to PostgreSQL (pg library & Pool)](../Backend/SQL/Answers/12%20-%20Node.js%20Integration/N01%20-%20How%20to%20connect%20Node.js%20to%20PostgreSQL%20(pg%20library%20%26%20Pool).md)
In Node.js, the standard library for PostgreSQL is `pg` (node-postgres). Instead of opening and closing a new `Client` for every request, we use a `Pool`, which keeps a set of reusable database connections ready. This makes our API much faster and prevents overloading PostgreSQL with too many connections.

**Hindi Recall:** Node.js mein PostgreSQL se connect karne ke liye `pg` library use hoti hai. Production mein `Client` ki jagah `Pool` use karte hain kyunki yeh connections ko reuse karta hai aur performance fast rakhta hai.

### 70. [N2. Parameterized Queries and Prepared Statements in pg](../Backend/SQL/Answers/12%20-%20Node.js%20Integration/N02%20-%20Parameterized%20Queries%20and%20Prepared%20Statements%20in%20pg.md)
Parameterized queries in `pg` use placeholders like `$1` and `$2` and pass values in a separate array. This stops SQL injection because PostgreSQL treats the values strictly as data, never as SQL commands. If you add a `name` property to the query object, `pg` also creates a named prepared statement so PostgreSQL can reuse the query plan.

**Hindi Recall:** `pg` mein `$1, $2` placeholders aur alag values array use karne ko parameterized query kehte hain, jo SQL injection se bachata hai. Agar query ko `name` de dein toh woh prepared statement ban jati hai aur DB plan reuse hota hai.

### 71. [N3. How to run PostgreSQL Transactions in Node.js](../Backend/SQL/Answers/12%20-%20Node.js%20Integration/N03%20-%20How%20to%20run%20PostgreSQL%20Transactions%20in%20Node.js.md)
To run a transaction in Node.js with `pg`, you must check out a single dedicated `client` using `pool.connect()`, because `pool.query()` may use different connections for each call. You run `BEGIN`, execute your queries on that same client, and run `COMMIT` if everything succeeds. If any error happens, you run `ROLLBACK` in the `catch` block and always call `client.release()` in `finally`.

**Hindi Recall:** Node.js mein transaction chalane ke liye `pool.connect()` se ek single client lena zaroori hai. `BEGIN` se start karein, sab sahi ho toh `COMMIT` karein, error aane par `ROLLBACK` karein aur `finally` mein `client.release()` karein.

### 72. [N4. Pagination in PostgreSQL with Node.js (Offset vs Keyset)](../Backend/SQL/Answers/12%20-%20Node.js%20Integration/N04%20-%20Pagination%20in%20PostgreSQL%20with%20Node.js%20(Offset%20vs%20Keyset).md)
Offset pagination uses `LIMIT` and `OFFSET`, which is simple for small datasets and page numbers, but gets slow on deep pages because PostgreSQL still scans and discards skipped rows. Keyset (cursor) pagination uses a `WHERE` filter on the last seen indexed value like `id` or `created_at`. Keyset pagination stays fast at any depth and avoids duplicate rows when new data is inserted.

**Hindi Recall:** Offset pagination (`LIMIT/OFFSET`) bade tables mein deep pages par slow ho jata hai kyunki DB ko purani rows scan karni padti hain. Keyset pagination mein last seen `id` ya date se `WHERE` lagate hain, jo index use karke hamesha fast chalta hai.

### 73. [N5. Bulk Insert in PostgreSQL with Node.js](../Backend/SQL/Answers/12%20-%20Node.js%20Integration/N05%20-%20Bulk%20Insert%20in%20PostgreSQL%20with%20Node.js.md)
Running one `INSERT` query per item in a loop is very slow because of network round-trips. In PostgreSQL with Node.js, the cleanest way to bulk insert is using `UNNEST` with array parameters, which inserts thousands of rows in a single query. For massive imports of millions of rows, PostgreSQL's `COPY` command is even faster.

**Hindi Recall:** Loop mein ek-ek karke `INSERT` chalana bahut slow hota hai. Node.js mein ek saath bulk insert karne ke liye `UNNEST` ke saath arrays pass karte hain, ya bahut bade data ke liye `COPY` command use karte hain.

### 74. [N6. Handling PostgreSQL Errors in Node.js (23505, 23503)](../Backend/SQL/Answers/12%20-%20Node.js%20Integration/N06%20-%20Handling%20PostgreSQL%20Errors%20in%20Node.js%20(23505%2C%2023503).md)
When a query fails, `pg` throws an error object containing a PostgreSQL SQLSTATE `code`, such as `23505` for unique constraint violations or `23503` for foreign key violations. Instead of returning a generic 500 error, we inspect `err.code` in our `catch` block and return a clean HTTP status like 409 Conflict or 400 Bad Request. We can also check `err.constraint` to know which exact column or rule failed.

**Hindi Recall:** PostgreSQL error mein `err.code` deta hai jaise `23505` (duplicate value) aur `23503` (invalid foreign key). Node.js mein `err.code` check karke user ko 500 ki jagah sahi 409 ya 400 status code bhejna chahiye.

## 13 - Real Project Design

### 75. [D1. Designing Authentication Schema in PostgreSQL](../Backend/SQL/Answers/13%20-%20Real%20Project%20Design/D01%20-%20Designing%20Authentication%20Schema%20in%20PostgreSQL.md)
A clean authentication schema separates core user identity, login credentials, and active refresh tokens or sessions. We store a unique email and a strong password hash (never plain text) using bcrypt or Argon2. Keeping refresh tokens in a separate table lets users log in from multiple devices and allows us to revoke individual sessions on logout.

**Hindi Recall:** Auth schema mein `users` table mein unique email aur hashed password rakhte hain (plain password kabhi nahi). Multi-device login aur logout support ke liye `refresh_tokens` ya `sessions` ki alag table banate hain.

### 76. [D2. Designing E-commerce Schema (Users, Products, Orders, Items)](../Backend/SQL/Answers/13%20-%20Real%20Project%20Design/D02%20-%20Designing%20E-commerce%20Schema%20(Users%2C%20Products%2C%20Orders%2C%20Items).md)
An e-commerce schema connects `users`, `products`, `orders`, and `order_items`. Because an order can have many products and a product can be in many orders, `order_items` acts as the join table. Importantly, we copy `unit_price` into `order_items` at purchase time so future product price changes never alter past order totals.

**Hindi Recall:** E-commerce mein `users`, `products`, `orders` aur `order_items` tables hoti hain. `order_items` mein kharidne ke time ka `unit_price` save karte hain taaki baad mein product ka price badalne par purane orders ka bill na bigde.

### 77. [D3. Designing Multi-Tenant Database Architecture](../Backend/SQL/Answers/13%20-%20Real%20Project%20Design/D03%20-%20Designing%20Multi-Tenant%20Database%20Architecture.md)
Multi-tenancy means one SaaS application serves multiple companies (tenants) safely. There are three main patterns: shared database with a `tenant_id` column, separate schemas per tenant, or separate databases per tenant. Most startups start with a shared table + `tenant_id` + PostgreSQL Row-Level Security (RLS) because it is easy to scale and maintain.

**Hindi Recall:** Multi-tenant architecture mein ek hi app kai companies ka data handle karta hai. Sabse common tarika shared tables mein `tenant_id` column rakhna aur Row-Level Security (RLS) se har tenant ka data alag rakhna hai.

### 78. [D4. Designing Audit Logs in PostgreSQL](../Backend/SQL/Answers/13%20-%20Real%20Project%20Design/D04%20-%20Designing%20Audit%20Logs%20in%20PostgreSQL.md)
Audit logs track who changed what data and when, which is essential for security and debugging. We create an append-only `audit_logs` table that stores the table name, record ID, action (`INSERT`, `UPDATE`, `DELETE`), actor ID, and `JSONB` columns for `old_data` and `new_data`. We can populate it from the application layer or automatically using PostgreSQL triggers.

**Hindi Recall:** Audit logs track karte hain ki kis user ne kab aur kya data change kiya. Iske liye ek append-only table banate hain jisme `old_data` aur `new_data` ko `JSONB` format mein save karte hain.

### 79. [D5. Implementing Soft Delete in PostgreSQL](../Backend/SQL/Answers/13%20-%20Real%20Project%20Design/D05%20-%20Implementing%20Soft%20Delete%20in%20PostgreSQL.md)
Soft delete means marking a record as deleted instead of permanently removing it with `DELETE`. We add a nullable `deleted_at TIMESTAMPTZ` column (or `is_deleted` boolean), and update it to `NOW()` when a user deletes the row. Every normal read query filters `WHERE deleted_at IS NULL`, and we can use partial indexes so unique constraints still work for active records.

**Hindi Recall:** Soft delete mein row ko permanently delete karne ki jagah `deleted_at` column mein timestamp set kar dete hain. Active records ke liye `WHERE deleted_at IS NULL` lagate hain aur partial unique index use karte hain.

### 80. [D6. Hospital Management and HRMS Schema Patterns](../Backend/SQL/Answers/13%20-%20Real%20Project%20Design/D06%20-%20Hospital%20Management%20and%20HRMS%20Schema%20Patterns.md)
Both Hospital Management and HRMS schemas rely on core entity tables, role/department links, and time-bound event tables. In a hospital system, `patients`, `doctors`, and `appointments` form the core, with exclusion constraints or unique slots to prevent double-booking. In an HRMS, `employees`, `departments`, `attendance`, and `payroll` track org hierarchy via a self-referencing `manager_id` and monthly salary records.

**Hindi Recall:** Hospital aur HRMS schemas mein core entities ke saath time-based records (appointments, attendance) aur hierarchy (`manager_id` self-reference) hoti hai. Double-booking rokne ke liye unique slot ya exclusion constraint lagate hain.

## 14 - Top Interview Queries and Scenarios

### 81. [IQ1. Find Second Highest Salary (and Nth Highest)](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ01%20-%20Find%20Second%20Highest%20Salary%20(and%20Nth%20Highest).md)
To find the second highest salary, I usually use `DENSE_RANK()` in a CTE or subquery. `DENSE_RANK()` handles ties properly so two people with the top salary don't break the result. For a quick answer on just the second highest, `MAX(salary)` where salary is less than the overall `MAX(salary)` also works cleanly. Wrapping it in `SELECT` or `COALESCE` returns `NULL` if no second salary exists.

**Hindi Recall:** Second ya Nth highest salary nikalne ke liye `DENSE_RANK()` best hai kyunki yeh duplicate salaries par rank skip nahi karta. Sirf 2nd highest ke liye `WHERE salary < (SELECT MAX(salary))` bhi simple aur fast hai.

### 82. [IQ2. Find and Delete Duplicate Emails](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ02%20-%20Find%20and%20Delete%20Duplicate%20Emails.md)
First, I find duplicate emails using `GROUP BY email` with `HAVING COUNT(*) > 1`. To delete duplicates while keeping one row—usually the oldest or lowest `id`—I use `ROW_NUMBER()` partitioned by `email` or a self-join `DELETE`. In PostgreSQL, `DELETE FROM ... USING` or a CTE with `id` makes the cleanup very clean and safe.

**Hindi Recall:** Duplicates dhoondhne ke liye `GROUP BY email HAVING COUNT(*) > 1` use karte hain. Delete karne ke liye `ROW_NUMBER()` se har email ka first `id` chhod kar baaki `rn > 1` rows delete kar dete hain.

### 83. [IQ3. Find Top N Records Per Group](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ03%20-%20Find%20Top%20N%20Records%20Per%20Group.md)
To get the top N records per group, like top 3 salaries per department, I use a window function inside a CTE. I partition by the group column, order by the metric descending, and filter where the rank is `<= N`. I choose `ROW_NUMBER()` for strictly N rows, or `DENSE_RANK()` if ties should be included.

**Hindi Recall:** Har group ke top N records nikalne ke liye `PARTITION BY` ke saath `ROW_NUMBER()` ya `DENSE_RANK()` use karte hain. Phir outer query me `WHERE rnk <= N` laga kar filter kar lete hain.

### 84. [IQ4. Running Total and Rolling Average Query](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ04%20-%20Running%20Total%20and%20Rolling%20Average%20Query.md)
I calculate running totals and rolling averages using window functions with `SUM()` or `AVG()`. For a running total, I order by date in the `OVER()` clause so it accumulates from the first row up to the current row. For a rolling average, like a 7-day average, I add a window frame like `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.

**Hindi Recall:** Running total ke liye `SUM() OVER (ORDER BY date)` aur rolling average ke liye `ROWS BETWEEN ... PRECEDING AND CURRENT ROW` frame use karte hain. Yeh bina self-join ke fast aur clean result deta hai.

### 85. [IQ5. Employee Manager Hierarchy Query (Self Join & Recursive CTE)](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ05%20-%20Employee%20Manager%20Hierarchy%20Query%20(Self%20Join%20%26%20Recursive%20CTE).md)
If I only need each employee's direct manager, I use a simple `LEFT JOIN` of the `employees` table to itself on `e.manager_id = m.id`. If I need the full management chain or org tree of unknown depth, I use a `WITH RECURSIVE` CTE. It starts from the top-level boss (`manager_id IS NULL`) and recursively joins down level by level.

**Hindi Recall:** Sirf direct manager chahiye toh table ka self `LEFT JOIN` kaafi hai. Poora org tree ya multi-level hierarchy nikalne ke liye `WITH RECURSIVE` CTE use karte hain.

### 86. [IQ6. Cohort Analysis and Retention Query Basics](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ06%20-%20Cohort%20Analysis%20and%20Retention%20Query%20Basics.md)
Cohort analysis groups users by when they signed up or made their first purchase, and then tracks how many return in later months. In SQL, I first find each user's cohort month using `MIN(created_at)` truncated to month. Then I join that with their activity table and calculate the month difference between activity and cohort.

**Hindi Recall:** Cohort analysis me users ko unke signup month ke hisaab se group karte hain, phir har aage ke month me kitne `DISTINCT` users wapas aaye yeh count karke retention nikalte hain.

### 87. [IQ7. Find Employees Earning More Than Their Manager](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ07%20-%20Find%20Employees%20Earning%20More%20Than%20Their%20Manager.md)
This is a classic self-join question. I join the `employees` table to itself—aliasing one as `e` for employee and the other as `m` for manager—matching `e.manager_id = m.id`. Then I simply filter with `WHERE e.salary > m.salary`. Using an `INNER JOIN` automatically excludes top-level employees who have no manager.

**Hindi Recall:** Isme `employees` table ko khud se `JOIN` karte hain (`e.manager_id = m.id`), aur `WHERE e.salary > m.salary` laga kar un employees ko nikal lete hain jo manager se zyada kama rahe hain.

### 88. [IQ8. Find Users Who Ordered in Consecutive Months](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ08%20-%20Find%20Users%20Who%20Ordered%20in%20Consecutive%20Months.md)
First, I get distinct `(user_id, order_month)` pairs using `DATE_TRUNC('month', order_date)` so multiple orders in the same month don't confuse the sequence. Then I use `LAG(order_month)` partitioned by `user_id` to see the user's previous order month. If the current month equals the previous month plus `INTERVAL '1 month'`, they ordered in consecutive months.

**Hindi Recall:** Pehle har user ke unique months nikalte hain, phir `LAG()` se pichhla month check karte hain. Agar current month `prev_month + INTERVAL '1 month'` ke barabar hai, toh user ne lagatar months me order kiya hai.

### 89. [IQ9. Common PostgreSQL Commands Cheat Sheet](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ09%20-%20Common%20PostgreSQL%20Commands%20Cheat%20Sheet.md)
In day-to-day PostgreSQL work, I use `psql` meta-commands like `\dt` to list tables, `\d table_name` to inspect columns and indexes, and `\l` to list databases. For performance and debugging, I rely on `EXPLAIN ANALYZE` and `pg_stat_activity`. For backups and restores, I use `pg_dump` and `pg_restore`.

**Hindi Recall:** PostgreSQL me `\l`, `\c`, `\dt`, aur `\d+` daily navigation ke liye best hain. Query debug karne ke liye `EXPLAIN ANALYZE` aur `pg_stat_activity`, aur backup ke liye `pg_dump` use karte hain.

### 90. [IQ10. Debugging a Slow Query Scenario in Interview](../Backend/SQL/Answers/14%20-%20Top%20Interview%20Queries%20and%20Scenarios/IQ10%20-%20Debugging%20a%20Slow%20Query%20Scenario%20in%20Interview.md)
When a query is slow, I first check `pg_stat_activity` to see if it's actually waiting on a lock rather than being slow itself. Next, I run `EXPLAIN (ANALYZE, BUFFERS)` to compare estimated vs actual rows and spot sequential scans or heavy sorts. From there, I usually fix missing indexes, rewrite non-sargable `WHERE` clauses, or run `ANALYZE` if table stats are stale.

**Hindi Recall:** Slow query debug karne ke liye pehle lock check karo, phir `EXPLAIN (ANALYZE, BUFFERS)` se Seq Scan ya galat row estimates pakdo. Uske baad sahi index lagao ya `VACUUM ANALYZE` chalao.

## 15 - Senior Topics

### 91. [SR1. How the PostgreSQL Query Planner and Cost Estimation Work](../Backend/SQL/Answers/15%20-%20Senior%20Topics/SR01%20-%20How%20the%20PostgreSQL%20Query%20Planner%20and%20Cost%20Estimation%20Work.md)
PostgreSQL uses a cost-based optimizer to pick the fastest execution plan for a query. It estimates how many rows each step will return using table statistics from `pg_statistic` and calculates a cost in arbitrary units based on disk I/O and CPU work. Then it compares plans—like Seq Scan vs Index Scan, or Nested Loop vs Hash Join—and picks the lowest-cost plan.

**Hindi Recall:** PostgreSQL ka planner cost-based hota hai—yeh I/O aur CPU cost calculate karke sabse sasta plan chunta hai. Sahi row estimation ke liye `ANALYZE` se updated table statistics hona bahut zaroori hai.

### 92. [SR2. Statistics and pg_stat_statements for Slow Query Tuning](../Backend/SQL/Answers/15%20-%20Senior%20Topics/SR02%20-%20Statistics%20and%20pg_stat_statements%20for%20Slow%20Query%20Tuning.md)
To tune a database proactively, I enable `pg_stat_statements`, which tracks every normalized query's execution count, total time, and mean time. I sort by `total_exec_time` to find queries consuming the most overall database time, not just single slow runs. I also check `pg_stat_user_tables` and run `ANALYZE` when autovacuum stats fall behind.

**Hindi Recall:** Production me top slow queries pakadne ke liye `pg_stat_statements` best tool hai. `total_exec_time` aur `mean_exec_time` dekh kar hum sabse zyada load dalne wali queries ko optimize karte hain.

### 93. [SR3. Lock Monitoring and Troubleshooting Blocked Queries](../Backend/SQL/Answers/15%20-%20Senior%20Topics/SR03%20-%20Lock%20Monitoring%20and%20Troubleshooting%20Blocked%20Queries.md)
When queries hang in production, I check `pg_stat_activity` together with `pg_blocking_pids(pid)` to immediately see which session is blocking others. Common culprits are long-running transactions holding row locks or `ALTER TABLE` waiting for an `ACCESS EXCLUSIVE` lock. Once identified, I inspect the blocker's query and either wait, `pg_cancel_backend`, or `pg_terminate_backend`.

**Hindi Recall:** Blocked queries pakadne ke liye `pg_stat_activity` me `pg_blocking_pids(pid)` use karte hain. DDL chalane se pehle `lock_timeout` set karna chahiye taaki poori app traffic queue na ho.

### 94. [SR4. Scaling PostgreSQL (Read Replicas vs Sharding)](../Backend/SQL/Answers/15%20-%20Senior%20Topics/SR04%20-%20Scaling%20PostgreSQL%20(Read%20Replicas%20vs%20Sharding).md)
Before sharding, I always scale vertically, optimize queries, and add connection pooling like PgBouncer. For read-heavy workloads, I add Read Replicas using streaming replication so `SELECT` queries spread across multiple nodes. Sharding—splitting data across independent servers by a shard key—is only needed when write volume or data size exceeds what a single primary can handle.

**Hindi Recall:** Reads scale karne ke liye Read Replicas best aur simple hain, par writes ek hi primary par jaate hain. Jab writes ya data size ek server se bada ho jaye, tabhi Sharding ki taraf jaate hain.

### 95. [SR5. High Availability and Failover in PostgreSQL](../Backend/SQL/Answers/15%20-%20Senior%20Topics/SR05%20-%20High%20Availability%20and%20Failover%20in%20PostgreSQL.md)
High availability in PostgreSQL means keeping a standby replica in sync via WAL streaming replication so it can take over if the primary fails. In production, we use a cluster manager like Patroni (with etcd/Consul) to handle health checks, leader election, and automatic failover without split-brain. A load balancer or PgBouncer then routes app traffic to the current primary.

**Hindi Recall:** High Availability ke liye WAL streaming replication ke saath standby server rakhte hain. Automatic failover aur split-brain se bachne ke liye production me Patroni jaise tools use kiye jaate hain.

