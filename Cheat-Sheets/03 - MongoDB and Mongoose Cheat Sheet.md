# ⚡ MongoDB & Mongoose — Complete Cheat Sheet (70 Q&As)

> Every single question from **MongoDB & Mongoose** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - MongoDB Fundamentals

### 1. [MF1. What is MongoDB and why use it](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF01%20-%20What%20is%20MongoDB%20and%20why%20use%20it.md)
MongoDB is a popular open-source NoSQL database that stores data in flexible, JSON-like documents instead of rigid tables.
Unlike SQL databases, you do not need to define a fixed schema before inserting data, so different documents in the same collection can have different fields.
We use MongoDB when our app handles unstructured or fast-changing data, needs rapid development, or must scale horizontally across multiple servers.

**Hindi Recall:** MongoDB ek NoSQL document database hai jo data ko JSON jaise documents mein store karta hai, bina fixed table schema ke.
Jab data structure baar-baar change ho ya app ko fast scale karna ho, tab MongoDB best choice hota hai.

### 2. [MF2. Difference between MongoDB and SQL (PostgreSQL-MySQL)](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF02%20-%20Difference%20between%20MongoDB%20and%20SQL%20(PostgreSQL-MySQL).md)
MongoDB is a NoSQL document database that stores data as JSON-like documents, while SQL databases like PostgreSQL and MySQL store data in tables with rows and columns.
MongoDB has a flexible schema, whereas SQL requires a predefined schema before you insert data.
SQL is great for complex joins and strict multi-table transactions, while MongoDB shines with hierarchical data, fast iteration, and horizontal scaling.

**Hindi Recall:** SQL databases mein data fixed tables aur rows mein hota hai aur joins use hote hain, jabki MongoDB mein data flexible JSON-like documents mein rehta hai.
Complex relationships ke liye SQL better hai, aur fast development ya flexible data ke liye MongoDB use hota hai.

### 3. [MF3. Database, Collection, Document and BSON Explained](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF03%20-%20Database%2C%20Collection%2C%20Document%20and%20BSON%20Explained.md)
In MongoDB, a Database is the top-level container that holds multiple Collections, just like a database holds tables in SQL.
A Collection is a group of related Documents, similar to a table, and a Document is a single record stored as key-value pairs like a JSON object.
Under the hood, MongoDB stores these documents in BSON, which stands for Binary JSON, because it is faster to parse and supports extra data types like Dates and ObjectIds.

**Hindi Recall:** MongoDB mein Database sabse upar hota hai, uske andar Collections hoti hain (jaise SQL tables), aur collection ke andar Documents hote hain (jaise rows).
MongoDB documents ko BSON (Binary JSON) format mein save karta hai jo fast hota hai aur Date, ObjectId jaise extra types support karta hai.

### 4. [MF4. What is ObjectId in MongoDB and how is it generated](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF04%20-%20What%20is%20ObjectId%20in%20MongoDB%20and%20how%20is%20it%20generated.md)
An `ObjectId` is the default 12-byte unique identifier that MongoDB automatically creates for the `_id` field of every new document if you do not provide one.
It is designed to be globally unique across distributed servers without needing a central auto-increment counter.
The 12 bytes consist of a 4-byte timestamp, a 5-byte random value unique to the machine and process, and a 3-byte incrementing counter.

**Hindi Recall:** `ObjectId` ek 12-byte ka unique ID hai jo MongoDB har naye document ke `_id` field mein khud generate karta hai.
Isme 4-byte timestamp, 5-byte random value aur 3-byte counter hota hai, isliye bina central server ke bhi yeh unique rehta hai.

### 5. [MF5. Common BSON Data Types in MongoDB](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF05%20-%20Common%20BSON%20Data%20Types%20in%20MongoDB.md)
Because MongoDB uses BSON instead of plain JSON, it supports standard JSON types along with several extra types needed for real applications.
The most common types are String, Number (Int32, Int64, Double, Decimal128), Boolean, Array, and Embedded Object.
Beyond JSON, BSON also provides `ObjectId` for unique IDs, `Date` for timestamps, `Null`, and `BinData` for storing binary files or buffers.

**Hindi Recall:** BSON mein normal JSON types (String, Number, Boolean, Array, Object) ke saath-saath `ObjectId`, `Date`, `Decimal128` aur `BinData` jaise extra data types milte hain.
Paise ya exact calculation ke liye `Decimal128` aur timestamps ke liye `Date` type use karna best rehta hai.

### 6. [MF6. Basic CRUD Operations (insert, find, update, delete)](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF06%20-%20Basic%20CRUD%20Operations%20(insert%2C%20find%2C%20update%2C%20delete).md)
CRUD stands for Create, Read, Update, and Delete, which are the four basic operations in MongoDB.
To create documents, we use `insertOne()` or `insertMany()`, and to read them, we use `find()` or `findOne()`.
To modify existing documents, we use `updateOne()` or `updateMany()` with operators like `$set`, and to remove them, we use `deleteOne()` or `deleteMany()`.

**Hindi Recall:** MongoDB mein CRUD ka matlab hai Create (`insertOne`/`insertMany`), Read (`find`/`findOne`), Update (`updateOne`/`updateMany`), aur Delete (`deleteOne`/`deleteMany`).
Update karte waqt `$set` jaise operators use karte hain taaki sirf wahi field change ho aur poora document replace na ho.

### 7. [MF7. MongoDB Shell (mongosh) Common Commands](../Backend/MongoDB/Answers/01%20-%20MongoDB%20Fundamentals/MF07%20-%20MongoDB%20Shell%20(mongosh)%20Common%20Commands.md)
`mongosh` is the modern interactive JavaScript shell used to connect to a MongoDB server, run queries, and manage databases from the terminal.
Common navigation commands include `show dbs` to list databases, `use <db>` to switch databases, and `show collections` to see collections inside the current database.
For inspecting data and stats, we often use `db.<collection>.find()`, `db.stats()`, and `cls` to clear the terminal screen.

**Hindi Recall:** `mongosh` MongoDB ka command-line shell hai jahan hum queries aur admin commands run karte hain.
Isme `show dbs`, `use <dbName>`, `show collections` aur `db.collection.find()` sabse zyada use hone wale basic commands hain.

## 02 - Querying and Update Operators

### 8. [MQ1. Comparison Operators ($eq, $ne, $gt, $lt, $in, $nin)](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ01%20-%20Comparison%20Operators%20(%24eq%2C%20%24ne%2C%20%24gt%2C%20%24lt%2C%20%24in%2C%20%24nin).md)
Comparison operators in MongoDB let us filter documents by comparing a field's value against a target value, just like `=`, `!=`, `>`, and `<` in SQL.
We use `$eq` for equal, `$ne` for not equal, `$gt` / `$gte` for greater than (or equal), and `$lt` / `$lte` for less than (or equal).
When we want to match against a list of possible values, we use `$in`, and to exclude a list of values, we use `$nin`.

**Hindi Recall:** Comparison operators se hum field ki value ko compare karke documents filter karte hain, jaise `$gt`, `$lt`, `$eq`, aur `$ne`.
Agar multiple values mein se kisi ek se match karna ho toh `$in`, aur unhe exclude karna ho toh `$nin` use karte hain.

### 9. [MQ2. Logical and Element Operators ($and, $or, $not, $exists, $type)](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ02%20-%20Logical%20and%20Element%20Operators%20(%24and%2C%20%24or%2C%20%24not%2C%20%24exists%2C%20%24type).md)
Logical operators combine multiple query conditions: `$and` requires all conditions to be true, `$or` requires at least one to be true, and `$not` negates a condition.
Note that passing multiple fields in a single filter object already acts as an implicit `$and`.
Element operators check the structure of documents: `$exists` checks whether a field is present, and `$type` checks the BSON data type of a field.

**Hindi Recall:** Logical operators (`$and`, `$or`, `$not`) multiple conditions ko combine ya invert karne ke kaam aate hain.
Element operators (`$exists`, `$type`) check karte hain ki document mein koi field maujood hai ya nahi aur uska BSON data type kya hai.

### 10. [MQ3. Array Query Operators ($all, $elemMatch, $size)](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ03%20-%20Array%20Query%20Operators%20(%24all%2C%20%24elemMatch%2C%20%24size).md)
MongoDB provides special operators to query arrays cleanly without needing complex joins.
`$all` checks that an array contains all the specified elements regardless of their order, while `$size` matches arrays that have an exact number of items.
`$elemMatch` is used for arrays of objects when you need a single array element to satisfy multiple conditions at the same time.

**Hindi Recall:** Array fields ko query karne ke liye `$all` (saari values honi chahiye), `$size` (exact array length), aur `$elemMatch` use hote hain.
Jab array ke andar objects hon aur ek hi object par multiple conditions lagani hon, tab `$elemMatch` lagana zaroori hota hai.

### 11. [MQ4. Update Operators ($set, $unset, $inc, $push, $pull, $addToSet)](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ04%20-%20Update%20Operators%20(%24set%2C%20%24unset%2C%20%24inc%2C%20%24push%2C%20%24pull%2C%20%24addToSet).md)
Update operators modify specific fields inside a document without overwriting the entire document.
`$set` adds or updates a field's value, `$unset` removes a field, and `$inc` increments or decrements a numeric value atomically.
For arrays, `$push` appends a new item, `$addToSet` appends an item only if it is not already present, and `$pull` removes items matching a condition.

**Hindi Recall:** Update operators poora document replace kiye bina sirf zaroori fields update karte hain: `$set` value set karta hai, `$unset` hatata hai, aur `$inc` number badhata/ghatata hai.
Arrays ke liye `$push` item add karta hai, `$addToSet` bina duplicate ke add karta hai, aur `$pull` matching item remove karta hai.

### 12. [MQ5. Projection, Sorting, Skipping and Limiting](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ05%20-%20Projection%2C%20Sorting%2C%20Skipping%20and%20Limiting.md)
Projection lets you choose which fields to include or exclude in the query result, reducing network payload and improving performance.
Sorting orders the results using `.sort()`, where `1` means ascending and `-1` means descending.
Skipping and limiting use `.skip()` and `.limit()` to jump over a number of documents and cap the result size, which is the standard way to implement pagination.

**Hindi Recall:** Projection se hum decide karte hain ki query mein kaunse fields wapas chahiye (`1` include, `0` exclude), jisse data transfer kam hota hai.
`.sort()` data ko order karta hai aur `.skip()` + `.limit()` milkar pagination implement karne ke kaam aate hain.

### 13. [MQ6. Upsert in MongoDB (updateOne with upsert true)](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ06%20-%20Upsert%20in%20MongoDB%20(updateOne%20with%20upsert%20true).md)
Upsert stands for "update or insert," and you enable it by passing `{ upsert: true }` as an option to `updateOne()` or `updateMany()`.
If MongoDB finds a document matching the filter, it updates that document normally.
If no matching document exists, MongoDB automatically creates and inserts a new document combining the filter fields and the update operators.

**Hindi Recall:** Upsert ka matlab hai "update ya insert": agar filter se document mil gaya toh update hoga, warna naya document insert ho jayega.
Isse `{ upsert: true }` option se use karte hain, aur `$setOnInsert` se sirf naye insert ke time ke fields set kar sakte hain.

### 14. [MQ7. Difference between find(), findOne() and countDocuments()](../Backend/MongoDB/Answers/02%20-%20Querying%20and%20Update%20Operators/MQ07%20-%20Difference%20between%20find()%2C%20findOne()%20and%20countDocuments().md)
`find()` searches a collection and returns a cursor to all matching documents, which you can iterate over, sort, or limit.
`findOne()` returns only the first matching document directly as a plain object (or `null` if none match), so you cannot chain `.sort()` or `.limit()` on it.
`countDocuments()` does not return documents at all; it returns the exact integer count of documents matching the filter.

**Hindi Recall:** `find()` saare matching documents ka ek cursor deta hai jisme `.sort()` ya `.limit()` laga sakte hain, jabki `findOne()` seedha pehla matching document (ya `null`) return karta hai.
`countDocuments()` documents return karne ke bajaye sirf matching documents ki exact ginti (number) return karta hai.

## 03 - Data Modeling and Relationships

### 15. [MD1. Embedded vs Referenced Documents (One-to-One, One-to-Many)](../Backend/MongoDB/Answers/03%20-%20Data%20Modeling%20and%20Relationships/MD01%20-%20Embedded%20vs%20Referenced%20Documents%20(One-to-One%2C%20One-to-Many).md)
In MongoDB, you can store related data inside the same document (embedding) or in a separate collection linked by an ID (referencing). Embedding is great for one-to-one or small one-to-many data that you always read together, because you get everything in a single fast query. Referencing is better when the related data is huge, grows without limit, or is shared across many documents.

**Hindi Recall:** Agar data chhota hai aur hamesha saath padha jaata hai, toh usse ek hi document mein embed kar dete hain — ek query mein sab mil jaata hai.
Agar data bahut bada hai ya baar-baar badhta rehta hai, toh alag collection mein rakh ke `ObjectId` se reference karte hain.

### 16. [MD2. Many-to-Many Relationships in MongoDB](../Backend/MongoDB/Answers/03%20-%20Data%20Modeling%20and%20Relationships/MD02%20-%20Many-to-Many%20Relationships%20in%20MongoDB.md)
In a many-to-many relationship, items in two collections can link to multiple items in each other, like students and courses. In MongoDB, we usually handle this by storing an array of `ObjectId` references on one or both sides. If the relationship itself has extra details like enrollment date or grade, we create a separate junction collection in the middle.

**Hindi Recall:** Many-to-many ke liye hum ek ya dono documents mein `ObjectId` ka array rakh sakte hain, jaise student ke andar `courseIds`.
Agar relation mein extra info bhi save karni ho (jaise grade ya date), toh beech mein ek alag junction collection bana lete hain.

### 17. [MD3. Schema Design Patterns (Bucket, Outlier, Extended Reference)](../Backend/MongoDB/Answers/03%20-%20Data%20Modeling%20and%20Relationships/MD03%20-%20Schema%20Design%20Patterns%20(Bucket%2C%20Outlier%2C%20Extended%20Reference).md)
MongoDB has common design patterns to solve real-world performance and size problems. The Bucket pattern groups many small events, like IoT sensor readings, into one document per hour or day to save space and speed up reads. The Outlier pattern handles rare documents with huge arrays by moving extra items to an overflow document. The Extended Reference pattern copies a few frequently needed fields, like a user's name, into another document to avoid expensive joins.

**Hindi Recall:** Bucket pattern mein bahut saare chhote records (jaise sensor data) ko ek time-bucket document mein group karte hain.
Outlier pattern rare bade documents ke extra data ko alag rakhta hai, aur Extended Reference mein thoda zaroori data copy kar lete hain taaki join na karna pade.

### 18. [MD4. Document Size Limit (16MB) and How to Handle Large Data](../Backend/MongoDB/Answers/03%20-%20Data%20Modeling%20and%20Relationships/MD04%20-%20Document%20Size%20Limit%20(16MB)%20and%20How%20to%20Handle%20Large%20Data.md)
Every MongoDB document has a strict maximum size limit of 16MB, including all its fields and nested arrays. This limit exists so a single document does not eat up too much RAM or network bandwidth. If you need to store large files like videos or PDFs, you can use GridFS, which splits the file into small 255KB chunks. For large growing arrays like comments or logs, you should move them into a separate referenced collection instead of embedding.

**Hindi Recall:** MongoDB mein ek document maximum 16MB ka hi ho sakta hai, taaki RAM aur network par zyada load na pade.
Badi files ke liye GridFS (ya S3 mein rakh ke URL save karna) use karte hain, aur badhte hue arrays ko alag collection mein shift kar dete hain.

### 19. [MD5. Schema Validation in MongoDB ($jsonSchema)](../Backend/MongoDB/Answers/03%20-%20Data%20Modeling%20and%20Relationships/MD05%20-%20Schema%20Validation%20in%20MongoDB%20(%24jsonSchema).md)
Even though MongoDB is schema-flexible, you can enforce rules on a collection using `$jsonSchema` validation. It checks data types, required fields, and value ranges right inside the database whenever you insert or update a document. If a document breaks the rules, MongoDB rejects the write with a validation error.

**Hindi Recall:** MongoDB flexible hai, lekin `$jsonSchema` laga kar hum database level par rules set kar sakte hain — jaise kaunsi field required hai ya age 18 se kam na ho.
Agar galat data insert ya update hoga, toh MongoDB khud error dekar usse rok dega.

### 20. [MD6. Normalization vs Denormalization in MongoDB](../Backend/MongoDB/Answers/03%20-%20Data%20Modeling%20and%20Relationships/MD06%20-%20Normalization%20vs%20Denormalization%20in%20MongoDB.md)
Normalization means splitting data into separate collections to avoid duplication, which makes updates easy and keeps data consistent. Denormalization means storing related or repeated data together in one document so reads are super fast without joins. In MongoDB, we usually lean toward denormalization for read-heavy apps, and use normalization when data changes often or is shared everywhere.

**Hindi Recall:** Normalization mein data ko alag collections mein rakhte hain taaki duplication na ho aur update aasan rahe.
Denormalization mein data ko ek saath embed ya copy kar dete hain taaki read ek hi query mein fast ho jaaye — MongoDB mein read speed ke liye yeh kaafi common hai.

## 04 - Indexing and Performance

### 21. [MI1. What is an Index in MongoDB and how does B-Tree work](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI01%20-%20What%20is%20an%20Index%20in%20MongoDB%20and%20how%20does%20B-Tree%20work.md)
An index in MongoDB is a special data structure that helps the database find documents quickly without scanning the entire collection, just like a book's index. MongoDB stores indexes in a B-Tree (balanced tree) structure where keys are kept in sorted order. When you run a query, MongoDB walks down the B-Tree in a few steps (`O(log n)`) to get the exact disk pointer to the matching document.

**Hindi Recall:** Index ek book ke index jaisa hota hai — bina index ke MongoDB ko har document check karna padta hai (`COLLSCAN`), jo slow hota hai.
MongoDB B-Tree use karta hai jisme keys sorted rehti hain, isliye query kuch hi steps mein seedhe document tak pahunch jaati hai.

### 22. [MI2. Types of Indexes (Single, Compound, Multikey, Text, TTL, Sparse, Partial)](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI02%20-%20Types%20of%20Indexes%20(Single%2C%20Compound%2C%20Multikey%2C%20Text%2C%20TTL%2C%20Sparse%2C%20Partial).md)
MongoDB offers different index types depending on how you query your data. Single and Compound indexes cover one or multiple fields, while a Multikey index automatically indexes every item inside an array. Text indexes support keyword search, TTL indexes auto-delete expired documents, and Sparse or Partial indexes keep index size small by indexing only matching documents.

**Hindi Recall:** MongoDB mein zaroorat ke hisaab se alag-alag indexes hote hain: ek field ke liye Single, multiple ke liye Compound, aur arrays ke liye Multikey.
TTL index purane documents ko auto-delete karta hai, aur Partial index sirf unhi documents ko index karta hai jo ek condition match karein.

### 23. [MI3. Compound Index and Prefix Rule](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI03%20-%20Compound%20Index%20and%20Prefix%20Rule.md)
A compound index is a single index built on multiple fields in a specific order, like `{ country: 1, city: 1, age: 1 }`. The Prefix Rule says that MongoDB can reuse this index for any query that filters on the leading fields from left to right. For example, it works for `country`, or `country + city`, or all three, but it cannot use the index if your query only filters on `city` or `age`.

**Hindi Recall:** Compound index ek saath multiple fields par banta hai, aur Prefix Rule ke hisaab se yeh left-to-right kaam karta hai.
Agar index `{ a, b, c }` par hai toh `a` ya `a + b` ki query mein chalega, lekin sirf `b` ya `c` par query karoge toh index use nahi hoga.

### 24. [MI4. ESR Rule (Equality, Sort, Range) for Compound Indexes](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI04%20-%20ESR%20Rule%20(Equality%2C%20Sort%2C%20Range)%20for%20Compound%20Indexes.md)
The ESR rule is a best practice for ordering fields inside a compound index: Equality first, Sort second, and Range last. Putting Equality fields first narrows down the data immediately, Sort next lets MongoDB return results already sorted without an in-memory sort, and Range last scans the remaining range cleanly. Following ESR avoids slow `SORT` stages and reduces the number of index keys scanned.

**Hindi Recall:** ESR rule compound index mein fields ka sahi order batata hai: pehle Equality (`=`), phir Sort, aur aakhir mein Range (`$gt`, `$lt`).
Is order se MongoDB ko memory mein alag se sorting nahi karni padti aur query bahut fast ho jaati hai.

### 25. [MI5. Covered Queries in MongoDB](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI05%20-%20Covered%20Queries%20in%20MongoDB.md)
A covered query is a query that MongoDB can answer completely from the index itself, without ever reading the actual document from disk. For a query to be covered, every field in the filter AND every field in the projection must be part of the index, and you must explicitly exclude `_id` (unless `_id` is in the index). In `explain()`, you will see `totalDocsExamined: 0`, which makes it the fastest possible query type.

**Hindi Recall:** Covered query woh hoti hai jiska poora jawab MongoDB sirf index se hi de deta hai, disk se actual document padhne ki zaroorat hi nahi padti.
Iske liye filter aur projection ke saare fields index mein hone chahiye aur `_id: 0` rakhna padta hai (`totalDocsExamined: 0`).

### 26. [MI6. Using explain('executionStats') (COLLSCAN vs IXSCAN)](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI06%20-%20Using%20explain('executionStats')%20(COLLSCAN%20vs%20IXSCAN).md)
We use `.explain("executionStats")` to see exactly how MongoDB runs a query and why it might be slow. It shows whether MongoDB did a `COLLSCAN` (scanning every document, which is bad) or an `IXSCAN` (using an index, which is fast). You should also compare `totalDocsExamined` and `totalKeysExamined` against `nReturned` — ideally they should be close to each other.

**Hindi Recall:** `explain("executionStats")` se hum dekh sakte hain ki query kaise chali — `COLLSCAN` matlab poora collection scan hua, aur `IXSCAN` matlab index use hua.
Hum `nReturned` aur `totalDocsExamined` compare karte hain; jitne kam extra docs scan honge, query utni fast hogi.

### 27. [MI7. Pagination Performance (skip-limit vs Cursor Pagination)](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI07%20-%20Pagination%20Performance%20(skip-limit%20vs%20Cursor%20Pagination).md)
Using `.skip(N).limit(10)` is easy for small pages, but it gets very slow on deep pages because MongoDB still has to scan and throw away all `N` skipped documents. Cursor-based (or keyset) pagination fixes this by using the last seen `_id` or timestamp with `$gt` or `$lt`. Since it jumps directly via an index, page 1000 is just as fast as page 1.

**Hindi Recall:** `skip().limit()` mein MongoDB ko pehle ke saare skipped documents padh ke discard karne padte hain, isliye bade page numbers par yeh slow ho jaata hai.
Cursor pagination mein hum last item ke `_id` ya timestamp se `$gt` filter lagate hain, jo index se seedhe jump karta hai aur hamesha fast rehta hai.

### 28. [MI8. How to Optimize Slow MongoDB Queries](../Backend/MongoDB/Answers/04%20-%20Indexing%20and%20Performance/MI08%20-%20How%20to%20Optimize%20Slow%20MongoDB%20Queries.md)
To fix a slow MongoDB query, I first run `.explain("executionStats")` to find out if it is doing a `COLLSCAN` or an in-memory sort. Then I add a proper compound index following the ESR rule, and use projections so we only return the fields the client actually needs. I also replace deep `skip()` pagination with cursor pagination, use `.lean()` in Mongoose to skip heavy hydration, and check `$match` placement in aggregations.

**Hindi Recall:** Slow query fix karne ke liye sabse pehle `explain("executionStats")` se `COLLSCAN` check karte hain aur ESR rule se sahi index lagate hain.
Saath hi sirf zaroori fields project karte hain, Mongoose mein `.lean()` use karte hain, aur `skip()` ki jagah cursor pagination apnate hain.

## 05 - Aggregation Framework

### 29. [MA1. What is MongoDB Aggregation Pipeline](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA01%20-%20What%20is%20MongoDB%20Aggregation%20Pipeline.md)
The MongoDB Aggregation Pipeline is a framework for processing and transforming data in stages. Documents pass through a sequence of stages, where each stage filters, groups, or reshapes the data and sends the result to the next stage. Think of it like a factory assembly line for database queries. It is much more powerful than a regular `find()` query because it can compute totals, averages, and join collections directly on the database server.

**Hindi Recall:** Aggregation Pipeline ek multi-step data processing line hai jahan documents ek stage se dusre stage mein jaate hain.
Har stage data ko filter, group ya transform karta hai aur next stage ko bhejta hai.
Yeh reporting, analytics aur complex calculations directly MongoDB server par karne ke liye use hota hai.

### 30. [MA2. Core Stages ($match, $group, $project, $sort, $limit, $skip)](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA02%20-%20Core%20Stages%20(%24match%2C%20%24group%2C%20%24project%2C%20%24sort%2C%20%24limit%2C%20%24skip).md)
These six stages are the building blocks of almost every MongoDB aggregation pipeline. `$match` filters documents like a `WHERE` clause, and `$group` combines documents to calculate sums, counts, or averages. `$project` chooses or renames fields in the output. Finally, `$sort`, `$skip`, and `$limit` order the results and handle pagination.

**Hindi Recall:** `$match` data filter karta hai aur `$group` unhe group karke sum ya count nikalta hai.
`$project` se hum decide karte hain ki output mein kaunse fields dikhenge.
`$sort`, `$skip`, aur `$limit` results ko order aur paginate karne ke kaam aate hain.

### 31. [MA3. $lookup Stage (Joining Collections) vs populate()](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA03%20-%20%24lookup%20Stage%20(Joining%20Collections)%20vs%20populate().md)
`$lookup` is a MongoDB aggregation stage that performs a left outer join between two collections directly inside the database. `populate()` is a Mongoose helper that runs separate `find()` queries behind the scenes and stitches the documents together in Node.js. `$lookup` is better for complex filtering, sorting, and analytics on joined data in a single query. `populate()` is simpler for basic CRUD APIs where you just need referenced fields.

**Hindi Recall:** `$lookup` database ke andar hi do collections ko join karta hai, bilkul SQL left join ki tarah.
`populate()` Mongoose ka feature hai jo alag queries chala kar Node.js mein data merge karta hai.
Analytics aur filtering ke liye `$lookup` best hai, aur simple CRUD ke liye `populate()` easy rehta hai.

### 32. [MA4. $unwind Stage for Array Processing](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA04%20-%20%24unwind%20Stage%20for%20Array%20Processing.md)
The `$unwind` stage takes a document containing an array and creates a separate output document for each element in that array. This makes it easy to filter, group, or count individual array items using normal pipeline stages. By default, if the array is empty or missing, `$unwind` drops that document. You can set `preserveNullAndEmptyArrays: true` to keep those documents.

**Hindi Recall:** `$unwind` kisi array field ke har element ke liye ek alag document bana deta hai.
Isse array ke andar ke items par `$match` ya `$group` lagana aasan ho jata hai.
Empty array wale documents ko bachane ke liye `preserveNullAndEmptyArrays: true` use karte hain.

### 33. [MA5. $addFields, $facet and $bucket Stages](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA05%20-%20%24addFields%2C%20%24facet%20and%20%24bucket%20Stages.md)
`$addFields` adds new computed fields or updates existing ones while keeping all other fields intact. `$facet` runs multiple independent pipelines in parallel on the same input, which is great for getting paginated data and total count in one query. `$bucket` groups documents into custom value ranges, like price brackets or age groups. Together, they power rich dashboards and search pages.

**Hindi Recall:** `$addFields` purane fields rakhte hue naye calculated fields add karta hai.
`$facet` ek hi query mein multiple pipelines chalata hai, jaise ek sath data aur total count nikalna.
`$bucket` values ko ranges (jaise price bands) mein group karne ke liye use hota hai.

### 34. [MA6. Aggregation Performance Optimization Best Practices](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA06%20-%20Aggregation%20Performance%20Optimization%20Best%20Practices.md)
To keep aggregation pipelines fast, always filter and sort as early as possible so indexes can be used. Putting `$match` and `$sort` at the very start reduces the number of documents flowing through the rest of the pipeline. Also, use `$project` early to drop heavy unused fields and keep memory usage low. Avoid unnecessary `$unwind` or `$lookup` on huge collections without supporting indexes.

**Hindi Recall:** Pipeline ko fast rakhne ke liye `$match` aur `$sort` ko sabse pehle rakho taaki indexes use ho sakein.
`$project` aur `$limit` jaldi lagane se memory aur data transfer kam hota hai.
`$lookup` ke `foreignField` par index hona chahiye aur `explain()` se query check karni chahiye.

### 35. [MA7. $graphLookup for Hierarchical Data](../Backend/MongoDB/Answers/05%20-%20Aggregation%20Framework/MA07%20-%20%24graphLookup%20for%20Hierarchical%20Data.md)
`$graphLookup` is an aggregation stage used to traverse recursive or tree-like relationships within a collection. For example, you can find all managers above an employee, all subcategories under a category, or replies in a nested comment thread. It keeps following references step by step until no more matches are found or a max depth is reached. This avoids writing recursive loops in Node.js.

**Hindi Recall:** `$graphLookup` tree ya hierarchy wale data ko recursively search karne ke liye use hota hai.
Jaise ek employee ke saare managers ya ek category ki saari subcategories ek hi query mein nikalna.
Isme `maxDepth` aur `depthField` se recursion depth control aur track kar sakte hain.

## 06 - Mongoose ODM (Node.js)

### 36. [MG1. What is Mongoose vs Native MongoDB Driver](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG01%20-%20What%20is%20Mongoose%20vs%20Native%20MongoDB%20Driver.md)
The Native MongoDB Driver is the official low-level package for connecting Node.js to MongoDB with minimal overhead. Mongoose is an ODM (Object Data Modeling) library built on top of the native driver that adds schemas, validation, middleware hooks, and helper methods like `populate()`. Use Mongoose when you want structured models and faster development in business apps. Use the native driver when you need raw performance or completely dynamic schemas.

**Hindi Recall:** Native MongoDB driver lightweight aur fast hai, par usme koi fixed schema ya validation nahi hoti.
Mongoose ek ODM library hai jo driver ke upar schemas, validation, hooks aur `populate()` jaise features deti hai.
Structured Node.js APIs ke liye Mongoose aur raw high-speed queries ke liye native driver use karte hain.

### 37. [MG2. Schema vs Model vs Document in Mongoose](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG02%20-%20Schema%20vs%20Model%20vs%20Document%20in%20Mongoose.md)
In Mongoose, a **Schema** is the blueprint that defines the structure, data types, defaults, and validation rules of your data. A **Model** is a class compiled from that schema, which gives you methods like `find()`, `create()`, and `updateOne()` to talk to a MongoDB collection. A **Document** is a single instance of a Model representing one record in the collection. Think of Schema as the blueprint, Model as the factory, and Document as the product.

**Hindi Recall:** Schema ek blueprint hai jo batata hai document mein kaunse fields aur validation rules honge.
Model schema se bana class hai jisse hum database queries (`find`, `create`) chalate hain.
Document ek single record hota hai jo Model ka instance hota hai aur `.save()` se DB mein store hota hai.

### 38. [MG3. Mongoose Middleware (pre and post Hooks)](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG03%20-%20Mongoose%20Middleware%20(pre%20and%20post%20Hooks).md)
Mongoose middleware, also called hooks, lets you run custom logic automatically before (`pre`) or after (`post`) certain operations like `save`, `find`, or `deleteOne`. A very common use case is hashing a user's password in a `pre("save")` hook before storing it in the database. Another common use is logging or cleaning up related records in a `post` hook. In modern Mongoose, `async` hooks simply return or throw errors without using `next()`.

**Hindi Recall:** Mongoose hooks (`pre` aur `post`) kisi operation se pehle ya baad mein automatic code chalane ke liye hote hain.
Jaise `pre("save")` mein password hash karna ya `post("findOneAndDelete")` mein related data delete karna.
Modern `async` hooks mein `next()` pass nahi karte, bas `return` ya `throw` kar dete hain.

### 39. [MG4. Population in Mongoose (populate, nested, virtual populate)](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG04%20-%20Population%20in%20Mongoose%20(populate%2C%20nested%2C%20virtual%20populate).md)
`populate()` in Mongoose automatically replaces a stored `ObjectId` reference with the actual document from another collection. You can also do **nested populate** to load references inside already populated documents, like loading a post's author and that author's company. **Virtual populate** lets you load child documents from the parent side without storing an array of child IDs on the parent. Behind the scenes, Mongoose runs extra `find()` queries and joins the results in Node.js.

**Hindi Recall:** `populate()` ek stored `ObjectId` ko dusre collection ke actual document se replace kar deta hai.
Nested populate se hum populated document ke andar ke references bhi ek sath fetch kar sakte hain.
Virtual populate parent mein IDs store kiye bina child documents ko reverse-link karke load karta hai.

### 40. [MG5. What is lean() and select() in Mongoose](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG05%20-%20What%20is%20lean()%20and%20select()%20in%20Mongoose.md)
By default, Mongoose queries return heavy Mongoose Documents with change tracking, getters, and methods like `.save()`. Calling `.lean()` tells Mongoose to return plain JavaScript objects instead, which makes read-only queries much faster and uses far less memory. Calling `.select()` chooses which fields to include or exclude from the database result. Using `.select()` and `.lean()` together is a standard best practice for fast GET APIs.

**Hindi Recall:** `.lean()` Mongoose document ki jagah plain JavaScript object return karta hai, jisse read queries fast aur lightweight hoti hain.
`.lean()` use karne par `.save()` aur virtuals kaam nahi karte, isliye yeh sirf read-only queries ke liye best hai.
`.select()` se hum sirf zaroori fields mangwate hain ya sensitive fields (jaise `-password`) exclude karte hain.

### 41. [MG6. Virtuals, Statics and Instance Methods in Mongoose](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG06%20-%20Virtuals%2C%20Statics%20and%20Instance%20Methods%20in%20Mongoose.md)
**Virtuals** are computed properties on a document that are not saved in MongoDB, like combining `firstName` and `lastName` into `fullName`. **Instance methods** live on individual documents (`user.comparePassword()`), so they have access to `this` as that specific record. **Statics** live on the Model itself (`User.findByEmail()`), so they are used for custom queries across the whole collection. Using all three keeps business logic clean and close to your data model.

**Hindi Recall:** Virtuals aise computed fields hote hain jo DB mein save nahi hote, jaise `firstName + lastName` se `fullName`.
Instance methods ek single document par chalte hain (`doc.method()`), aur Statics poore Model par (`User.findByEmail()`).
Inme `this` use karne ke liye normal `function()` likhna chahiye, arrow function nahi.

### 42. [MG7. Difference between updateOne() and findOneAndUpdate()](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG07%20-%20Difference%20between%20updateOne()%20and%20findOneAndUpdate().md)
`updateOne()` updates the first matching document and returns only a status object with counts like `matchedCount` and `modifiedCount`. `findOneAndUpdate()` updates the document and returns the actual document itself. Use `updateOne()` when you do not need the updated record back, because it is slightly lighter. Use `findOneAndUpdate()` with `{ new: true }` when your API needs to send the updated document in the response.

**Hindi Recall:** `updateOne()` document update karke sirf counts (`modifiedCount`) return karta hai, actual document nahi deta.
`findOneAndUpdate()` atomic update karta hai aur `{ new: true }` ke sath updated document wapas return karta hai.
Dono mein schema validation chalane ke liye `{ runValidators: true }` pass karna zaroori hota hai.

### 43. [MG8. Handling Mongoose Errors (CastError, ValidationError, 11000)](../Backend/MongoDB/Answers/06%20-%20Mongoose%20ODM%20(Node.js)/MG08%20-%20Handling%20Mongoose%20Errors%20(CastError%2C%20ValidationError%2C%2011000).md)
In Express/Node.js apps, three Mongoose errors happen most often and should be mapped to clean HTTP status codes. A **CastError** happens when an invalid ID format (like a bad `ObjectId`) is passed, and should return `400 Bad Request`. A **ValidationError** happens when required fields or schema rules fail, also returning `400`. Error code **11000** is a MongoDB duplicate key error on a `unique` index, which should return `409 Conflict`.

**Hindi Recall:** `CastError` tab aata hai jab galat `ObjectId` ya galat type pass ho, ispar `400` return karte hain.
`ValidationError` schema rules fail hone par aata hai (`400`), aur `11000` unique field duplicate hone par (`409 Conflict`).
In teeno ko central Express error middleware mein handle karna best practice hai.

## 07 - Transactions and Concurrency

### 44. [MT1. Single-Document Atomicity vs Multi-Document Transactions](../Backend/MongoDB/Answers/07%20-%20Transactions%20and%20Concurrency/MT01%20-%20Single-Document%20Atomicity%20vs%20Multi-Document%20Transactions.md)
In MongoDB, any write operation on a single document is atomic by default, meaning it either succeeds completely or fails completely. Because related data can be embedded in one document, you often do not need a transaction at all. When you must update multiple documents or collections together, like transferring money between two accounts, you use multi-document ACID transactions. They ensure all changes commit together or roll back together if anything fails.

**Hindi Recall:** MongoDB me ek single document par koi bhi write operation by default atomic hota hai — ya toh poora hoga ya bilkul nahi. Agar multiple documents ek saath update karne ho (jaise bank transfer), tab multi-document ACID transaction use karte hain taaki sab ek saath commit ya rollback ho.

### 45. [MT2. How MongoDB ACID Transactions Work in Mongoose](../Backend/MongoDB/Answers/07%20-%20Transactions%20and%20Concurrency/MT02%20-%20How%20MongoDB%20ACID%20Transactions%20Work%20in%20Mongoose.md)
In Mongoose, you run an ACID transaction by starting a `ClientSession` with `mongoose.startSession()`. Inside a transaction, you pass that `{ session }` option to every read and write query so they all run as one unit. The easiest and safest way is `session.withTransaction()`, which automatically commits on success, aborts on error, and retries transient failures.

**Hindi Recall:** Mongoose me transaction chalane ke liye `mongoose.startSession()` se session banate hain aur har query me `{ session }` pass karte hain. `session.withTransaction()` sabse safe tarika hai kyunki yeh khud commit, rollback aur retry handle kar leta hai, aur end me `endSession()` zaroor call karte hain.

### 46. [MT3. Read Concern and Write Concern (majority, w 1)](../Backend/MongoDB/Answers/07%20-%20Transactions%20and%20Concurrency/MT03%20-%20Read%20Concern%20and%20Write%20Concern%20(majority%2C%20w%201).md)
Write concern controls how many replica set members must acknowledge a write before MongoDB returns success to the client. `w: 1` means only the primary needs to confirm, which is fast, while `w: "majority"` waits for most nodes to save the data so it is safe from failover loss. Read concern controls what data a query can see, such as `"local"` for the node's latest data or `"majority"` to read only data safely replicated to most nodes.

**Hindi Recall:** Write concern batata hai ki write success bolne se pehle kitne nodes par data save hona chahiye — `w: 1` fast hai aur `w: "majority"` safe hai. Read concern decide karta hai ki query ko kaunsa data dikhega, jaise `"majority"` sirf wahi data padhta hai jo zyada tar nodes par replicate ho chuka ho.

### 47. [MT4. Read Preference (primary, secondaryPreferred)](../Backend/MongoDB/Answers/07%20-%20Transactions%20and%20Concurrency/MT04%20-%20Read%20Preference%20(primary%2C%20secondaryPreferred).md)
Read preference tells the MongoDB driver which replica set member should handle read queries. The default is `primary`, which always reads from the primary node so you get the freshest data. Options like `secondaryPreferred` read from a secondary node when available and fall back to the primary if none are up, which helps offload heavy analytics or reporting queries.

**Hindi Recall:** Read preference driver ko batata hai ki read query kis node par bhejni hai. Default `primary` hota hai jo hamesha latest data deta hai, jabki `secondaryPreferred` reports ya heavy reads ko secondary par bhej kar primary ka load kam karta hai (thoda stale data chalega).

### 48. [MT5. Optimistic Concurrency Control (__v Version Key) in Mongoose](../Backend/MongoDB/Answers/07%20-%20Transactions%20and%20Concurrency/MT05%20-%20Optimistic%20Concurrency%20Control%20(__v%20Version%20Key)%20in%20Mongoose.md)
Optimistic Concurrency Control prevents two users from accidentally overwriting each other's updates without using heavy database locks. Mongoose adds a `__v` version field to every document, and when `optimisticConcurrency: true` is enabled in the schema, every `save()` checks that `__v` in the database still matches the version you loaded. If someone else updated the document first, `__v` has changed and Mongoose throws a `VersionError` so you can reload or retry.

**Hindi Recall:** Optimistic Concurrency Control bina lock lagaye concurrent updates se data overwrite hone se bachata hai. Schema me `optimisticConcurrency: true` set karne par Mongoose `save()` ke waqt `__v` version check karta hai — agar beech me kisi aur ne update kar diya toh `VersionError` throw hota hai.

## 08 - Replication, Sharding and Scaling

### 49. [MS1. What is a Replica Set and Automatic Failover](../Backend/MongoDB/Answers/08%20-%20Replication%2C%20Sharding%20and%20Scaling/MS01%20-%20What%20is%20a%20Replica%20Set%20and%20Automatic%20Failover.md)
A replica set is a group of `mongod` instances that store the exact same dataset to provide high availability and redundancy. It has one primary node that accepts all writes, and multiple secondary nodes that continuously copy data from the primary. If the primary goes down or loses network contact, the remaining nodes hold an election and automatically promote a secondary to be the new primary, usually within a few seconds.

**Hindi Recall:** Replica set `mongod` servers ka ek group hota hai jisme same data ki copies rakhi jaati hain taaki app hamesha available rahe. Ek primary node writes leta hai aur secondaries usko copy karte hain; agar primary down ho jaye toh bache hue nodes election karke ek secondary ko naya primary bana dete hain.

### 50. [MS2. What is Oplog in MongoDB](../Backend/MongoDB/Answers/08%20-%20Replication%2C%20Sharding%20and%20Scaling/MS02%20-%20What%20is%20Oplog%20in%20MongoDB.md)
The oplog (operations log) is a special capped collection named `oplog.rs` inside the `local` database of every replica set member. It records every write operation (insert, update, delete) that changes data on the primary in an idempotent format. Secondary nodes continuously tail the primary's oplog and replay those operations on their own data to stay in sync.

**Hindi Recall:** Oplog (`local.oplog.rs`) ek special capped collection hoti hai jo primary par hone wale har write operation ko record karti hai. Secondary nodes lagatar primary ke oplog ko read karke wahi operations apne upar replay karte hain taaki data sync me rahe; Change Streams bhi isi par kaam karte hain.

### 51. [MS3. What is Sharding and When to Use It](../Backend/MongoDB/Answers/08%20-%20Replication%2C%20Sharding%20and%20Scaling/MS03%20-%20What%20is%20Sharding%20and%20When%20to%20Use%20It.md)
Sharding is MongoDB's way of scaling horizontally by splitting a large collection across multiple independent servers (shards). Each shard holds only a portion of the data, and a `mongos` router sits in front of the cluster so your app queries it just like a single database. You should only shard when vertical scaling (bigger RAM/CPU/disk) is no longer enough, such as when data exceeds a single server's storage or write throughput bottlenecks one primary.

**Hindi Recall:** Sharding horizontal scaling ka tarika hai jisme bada data multiple servers (shards) me baant diya jaata hai aur `mongos` router queries ko sahi shard par bhejta hai. Jab ek server ki RAM, disk ya write capacity kam padne lage tab sharding use karte hain, kyunki yeh setup me complexity badhata hai.

### 52. [MS4. Shard Key Selection (Hashed vs Ranged)](../Backend/MongoDB/Answers/08%20-%20Replication%2C%20Sharding%20and%20Scaling/MS04%20-%20Shard%20Key%20Selection%20(Hashed%20vs%20Ranged).md)
A shard key is the field (or compound fields) MongoDB uses to decide which shard stores each document, and choosing a bad one is hard to fix later. Ranged sharding groups documents with close values together on the same shard, which makes range queries fast, but monotonic keys like timestamps or `ObjectId` can create a write hotspot on one shard. Hashed sharding hashes the key value so writes spread evenly across all shards, though range queries must hit every shard.

**Hindi Recall:** Shard key decide karti hai ki kaunsa document kis shard par jayega. Ranged sharding range queries ke liye fast hai par increasing keys (`_id`, timestamp) se ek hi shard par write hotspot ban sakta hai; hashed sharding writes ko saare shards par barabar baant deti hai.

### 53. [MS5. WiredTiger Storage Engine and Compression](../Backend/MongoDB/Answers/08%20-%20Replication%2C%20Sharding%20and%20Scaling/MS05%20-%20WiredTiger%20Storage%20Engine%20and%20Compression.md)
WiredTiger is MongoDB's default storage engine that manages how data is stored in memory and on disk. It uses document-level concurrency control instead of locking the whole database or collection, so many clients can write to different documents at the same time. It also compresses both collection data (Snappy by default, or zstd) and indexes (prefix compression) to save disk space and reduce disk I/O.

**Hindi Recall:** WiredTiger MongoDB ka default storage engine hai jo document-level locking deta hai, matlab alag-alag documents par ek saath writes ho sakte hain. Yeh data ko Snappy/zstd aur indexes ko prefix compression se compress karke disk space aur I/O dono bachata hai.

### 54. [MS6. Connection Pooling in MongoDB and Mongoose](../Backend/MongoDB/Answers/08%20-%20Replication%2C%20Sharding%20and%20Scaling/MS06%20-%20Connection%20Pooling%20in%20MongoDB%20and%20Mongoose.md)
Opening a new TCP and TLS connection to MongoDB for every HTTP request is slow and can overwhelm the database. A connection pool keeps a reusable cache of open database connections in your Node.js app, so queries grab an idle connection, run, and return it to the pool. In Mongoose, you should connect once when the app starts and tune `maxPoolSize` and `minPoolSize` to match your traffic and server limits.

**Hindi Recall:** Har request par naya DB connection kholna slow hota hai, isliye connection pool pehle se khule connections ko reuse karta hai. Mongoose me app start hote waqt sirf ek baar `mongoose.connect()` call karte hain aur traffic ke hisaab se `maxPoolSize` aur `minPoolSize` set karte hain.

## 09 - Security and Backup

### 55. [MSC1. Preventing NoSQL Injection ($ne, $gt, express-mongo-sanitize)](../Backend/MongoDB/Answers/09%20-%20Security%20and%20Backup/MSC01%20-%20Preventing%20NoSQL%20Injection%20(%24ne%2C%20%24gt%2C%20express-mongo-sanitize).md)
NoSQL injection happens when an attacker sends JSON objects containing MongoDB operators like `{ "$ne": null }` or `{ "$gt": "" }` instead of plain strings in `req.body` or `req.query`. If your app passes that unvalidated input straight into `findOne()`, it can bypass login checks or leak records. You prevent it by validating input types with Zod or Joi, using Mongoose schema casting, and stripping keys starting with `$` or containing `.` using `express-mongo-sanitize`.

**Hindi Recall:** NoSQL injection tab hota hai jab attacker plain string ki jagah `{ "$ne": "" }` jaise MongoDB operators JSON me bhej kar login bypass kar deta hai. Ise rokne ke liye Zod/Joi se input type validate karein aur `express-mongo-sanitize` middleware se `$` aur `.` wale keys hata dein.

### 56. [MSC2. Authentication, RBAC and TLS-SSL in MongoDB](../Backend/MongoDB/Answers/09%20-%20Security%20and%20Backup/MSC02%20-%20Authentication%2C%20RBAC%20and%20TLS-SSL%20in%20MongoDB.md)
Securing MongoDB starts with enabling authentication (SCRAM-SHA-256 by default) so no client can connect without valid credentials. Role-Based Access Control (RBAC) follows the least-privilege principle by giving each app user only the roles it needs, like `readWrite` on one database instead of root access. Finally, TLS/SSL encrypts all traffic between your Node.js app and MongoDB (and between replica nodes) so passwords and data cannot be sniffed on the network.

**Hindi Recall:** MongoDB security ke teen main pillars hain: Authentication (SCRAM-SHA-256 se login), RBAC (har app user ko sirf zaroori database permissions dena), aur TLS/SSL (network par jaane wale data aur passwords ko encrypt rakhna). Production me IP allowlist ya VPC bhi zaroor lagate hain.

### 57. [MSC3. Backup and Restore (mongodump, mongorestore, Atlas)](../Backend/MongoDB/Answers/09%20-%20Security%20and%20Backup/MSC03%20-%20Backup%20and%20Restore%20(mongodump%2C%20mongorestore%2C%20Atlas).md)
For smaller databases or manual exports, MongoDB provides `mongodump` to create a binary BSON backup and `mongorestore` to load it back. For large production databases, `mongodump` can add heavy read load and only captures a point-in-time snapshot unless `--oplog` is used. That is why production teams prefer MongoDB Atlas Continuous Cloud Backup or filesystem/disk snapshots, which support fast Point-in-Time Recovery (PITR) to any exact second.

**Hindi Recall:** Chhote DB ya manual export ke liye `mongodump` (BSON backup) aur `mongorestore` use karte hain, aur consistent backup ke liye `--oplog` lagate hain. Badi production apps me MongoDB Atlas Continuous Backup ya disk snapshots use hote hain jinse kisi bhi exact second par Point-in-Time Recovery ho sakti hai.

### 58. [MSC4. Change Streams for Real-Time Events](../Backend/MongoDB/Answers/09%20-%20Security%20and%20Backup/MSC04%20-%20Change%20Streams%20for%20Real-Time%20Events.md)
Change Streams let your Node.js application listen to real-time data changes (inserts, updates, deletes) in a collection, database, or entire cluster without polling. Under the hood, MongoDB reads the replica set oplog and pushes matching events over an open cursor. You can even pass an aggregation pipeline to filter specific events and save the event's `_id` resume token so your app can pick up where it left off after a restart.

**Hindi Recall:** Change Streams se aap bina baar-baar polling kiye MongoDB me hone wale real-time inserts, updates aur deletes ko listen kar sakte hain. Yeh internally replica set ke oplog par kaam karta hai aur har event ke saath ek resume token (`_id`) deta hai taaki app restart hone par bhi koi event miss na ho.

## 10 - Real Project Design

### 59. [MP1. Designing E-commerce Schema in MongoDB](../Backend/MongoDB/Answers/10%20-%20Real%20Project%20Design/MP01%20-%20Designing%20E-commerce%20Schema%20in%20MongoDB.md)
In an e-commerce app, I use a hybrid approach: I reference big or independent collections and embed small snapshot data. Users and Products stay in separate collections because products can be huge and change often. Orders live in their own collection, but each order embeds a snapshot of the product name and price at purchase time so past invoices never change if a product price updates later.

**Hindi Recall:** E-commerce me `users`, `products` aur `orders` alag collections me rakhte hain.
Order ke andar `items` ka price aur title snapshot embed karte hain taaki baad me product price change hone par purana bill na badle.

### 60. [MP2. Implementing Soft Delete with Partial Unique Index](../Backend/MongoDB/Answers/10%20-%20Real%20Project%20Design/MP02%20-%20Implementing%20Soft%20Delete%20with%20Partial%20Unique%20Index.md)
Soft delete means we mark a record as deleted using `isDeleted: true` or `deletedAt` instead of removing it from the database. The main problem is a normal unique index on `email` will block a user from signing up again with the same email after deleting their account. To solve this, I create a partial unique index that only enforces uniqueness when `isDeleted` is `false`.

**Hindi Recall:** Soft delete me data delete nahi karte, bas `isDeleted: true` mark karte hain.
Partial unique index lagane se sirf active (`isDeleted: false`) users ka email unique rehta hai, aur deleted email se naya signup ho sakta hai.

### 61. [MP3. Designing OTP-Session Expiry with TTL Indexes](../Backend/MongoDB/Answers/10%20-%20Real%20Project%20Design/MP03%20-%20Designing%20OTP-Session%20Expiry%20with%20TTL%20Indexes.md)
For OTPs and login sessions, I store them in MongoDB with a TTL (Time-To-Live) index so they delete automatically after expiring. A TTL index works on a `Date` field and tells MongoDB to remove the document once that time passes. MongoDB runs a background task about every 60 seconds to clean up expired documents, so we don't need any extra cron job.

**Hindi Recall:** OTP aur session ke liye `expiresAt` Date field par TTL index (`expireAfterSeconds: 0`) lagate hain.
MongoDB har 60 second me expired docs auto-delete karta hai, par code me bhi `expiresAt > now` check karna zaroori hai.

### 62. [MP4. Designing Chat-Notification Schema in MongoDB](../Backend/MongoDB/Answers/10%20-%20Real%20Project%20Design/MP04%20-%20Designing%20Chat-Notification%20Schema%20in%20MongoDB.md)
For a chat app, I use two main collections: `conversations` and `messages`, instead of embedding all messages inside one conversation document. A busy chat can have thousands of messages and easily hit MongoDB's 16MB limit, so keeping messages in their own collection scales cleanly. For notifications, I keep a separate `notifications` collection with `userId`, `isRead`, and a compound index so unread counts load fast.

**Hindi Recall:** Chat me `conversations` aur `messages` alag collections rakhte hain taaki 16MB limit na hit ho.
`conversationId` aur `createdAt` par compound index se chat history aur unread notifications fast load hote hain.

### 63. [MP5. Avoiding N+1 Queries in Node.js + MongoDB](../Backend/MongoDB/Answers/10%20-%20Real%20Project%20Design/MP05%20-%20Avoiding%20N%2B1%20Queries%20in%20Node.js%20%2B%20MongoDB.md)
An N+1 query happens when we fetch 1 list of items (1 query) and then loop over each item to run another DB query (N queries), like fetching 50 orders and then querying the user for each order one by one. This slows down the app due to too many network round-trips. In MongoDB, we fix it by using `.populate()`, `$in` batching, or `$lookup` in an aggregation pipeline so everything loads in 1 or 2 queries.

**Hindi Recall:** Loop ke andar DB query chalane se N+1 problem hoti hai aur app slow ho jaata hai.
Isko `.populate()`, `$in` batch query, ya aggregation `$lookup` use karke 1–2 queries me solve karte hain.

## 11 - Top Interview Queries and Scenarios

### 64. [MIQ1. Find Duplicate Emails Using Aggregation](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ01%20-%20Find%20Duplicate%20Emails%20Using%20Aggregation.md)
To find duplicate emails in MongoDB, I use an aggregation pipeline with `$group` and `$match`. First, I group all documents by `email` and count how many times each email appears using `$sum: 1`. Then I filter with `$match` where `count` is greater than 1, and optionally collect the duplicate document IDs using `$push`.

**Hindi Recall:** Duplicate emails nikalne ke liye pehle `$group` se email wise count (`$sum: 1`) aur IDs (`$push`) nikalte hain.
Phir `$match` me `count: { $gt: 1 }` laga kar sirf duplicate emails filter kar lete hain.

### 65. [MIQ2. Calculate Total Sales and Top N Products Per Category](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ02%20-%20Calculate%20Total%20Sales%20and%20Top%20N%20Products%20Per%20Category.md)
To get total sales and top N products per category, I use an aggregation pipeline. First, I `$group` by `category` and `productId` to sum each product's sales, then `$sort` by sales descending. Next, I `$group` again by `category` to sum the category total and `$push` products into an array, and finally use `$slice` to keep only the top N items.

**Hindi Recall:** Pehle `category + product` par `$group` karke sales sum karte hain aur descending `$sort` karte hain.
Phir `category` par `$group` karke `$push` se list banate hain aur `$slice` se top N products nikalte hain.

### 66. [MIQ3. Update Nested Array Element Safely ($ positional operator)](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ03%20-%20Update%20Nested%20Array%20Element%20Safely%20(%24%20positional%20operator).md)
To update a specific element inside an array, we match the document and the array element in the filter, then use the `$` positional operator in `$set`. The `$` acts as a placeholder for the first array element that matched the filter condition. If we need to update multiple matching elements or deeply nested arrays, we use `$[]` or `arrayFilters` (`$[elem]`).

**Hindi Recall:** Array ke andar kisi ek element ko update karne ke liye filter me uski condition daalte hain aur `$set` me `$` positional operator use karte hain.
Agar multiple ya nested array items update karne ho toh `arrayFilters` (`$[el]`) use karte hain.

### 67. [MIQ4. Paginated Search with Total Count Using $facet](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ04%20-%20Paginated%20Search%20with%20Total%20Count%20Using%20%24facet.md)
When building a search API, the frontend usually needs both the current page of results and the total matching count. Instead of running two separate queries, we can use `$facet` in one aggregation pipeline after `$match`. `$facet` runs multiple sub-pipelines in parallel on the matched documents: one branch counts the total, and the other sorts, skips, and limits for the page.

**Hindi Recall:** Ek hi query me paginated data aur total count dono nikalne ke liye `$match` ke baad `$facet` use karte hain.
Ek branch me `$count` aur dusri me `$sort`, `$skip`, `$limit` chala kar dono results ek saath mil jaate hain.

### 68. [MIQ5. Inventory Deduction Safely Without Overselling](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ05%20-%20Inventory%20Deduction%20Safely%20Without%20Overselling.md)
If two users buy the last item at the same time, reading the stock in Node.js first and then updating it causes a race condition and overselling. To prevent this, I do an atomic check-and-update in a single MongoDB operation using `findOneAndUpdate`. I put `stock: { $gte: qty }` inside the filter and `$inc: { stock: -qty }` in the update, so MongoDB locks that document and never lets stock go negative.

**Hindi Recall:** Overselling rokne ke liye Node.js me stock check karke save nahi karte, balki ek atomic `findOneAndUpdate` chalate hain.
Filter me `stock: { $gte: qty }` aur update me `$inc: { stock: -qty }` rakhne se stock kabhi minus me nahi jaata.

### 69. [MIQ6. Debugging a Slow MongoDB Query in Interview](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ06%20-%20Debugging%20a%20Slow%20MongoDB%20Query%20in%20Interview.md)
When a MongoDB query is slow, I first run `.explain("executionStats")` on it to see how MongoDB executes it. I check if the query is doing a `COLLSCAN` (full collection scan) instead of an `IXSCAN` (index scan), and compare `totalDocsExamined` against `nReturned`. If it examines way too many documents, I add a compound index following the ESR rule (Equality, Sort, Range) and use `.select()` projection.

**Hindi Recall:** Slow query debug karne ke liye `.explain("executionStats")` chala kar `COLLSCAN` vs `IXSCAN` aur `totalDocsExamined` check karte hain.
Phir ESR rule (Equality, Sort, Range) ke hisaab se compound index bana kar aur projection laga kar query fast karte hain.

### 70. [MIQ7. MongoDB Common Commands Cheat Sheet](../Backend/MongoDB/Answers/11%20-%20Top%20Interview%20Queries%20and%20Scenarios/MIQ07%20-%20MongoDB%20Common%20Commands%20Cheat%20Sheet.md)
In interviews, knowing the core `mongosh` and CRUD commands helps you write queries quickly on a whiteboard. We use `show dbs` and `use <db>` to switch databases, and `db.<col>` methods like `find`, `insertOne`, `updateOne`, `deleteOne`, and `aggregate` for data operations. For performance, `createIndex`, `getIndexes`, and `explain("executionStats")` are the most important commands to remember.

**Hindi Recall:** Interview me basic `mongosh` commands jaise `use db`, `find`, `updateOne`, `aggregate` aur `createIndex` yaad rakhna helpful hota hai.
Performance ke liye `getIndexes()` aur `.explain("executionStats")` sabse zyada pooche jaate hain.

