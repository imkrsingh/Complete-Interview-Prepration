# MD3. Schema Design Patterns (Bucket, Outlier, Extended Reference)

**Interview Answer (Simple):**
MongoDB has common design patterns to solve real-world performance and size problems. The Bucket pattern groups many small events, like IoT sensor readings, into one document per hour or day to save space and speed up reads. The Outlier pattern handles rare documents with huge arrays by moving extra items to an overflow document. The Extended Reference pattern copies a few frequently needed fields, like a user's name, into another document to avoid expensive joins.

**Key Points:**
- **Bucket Pattern:** Group time-series or log items into one document per time window.
- **Outlier Pattern:** Flag rare mega-documents (`hasExtras: true`) and store overflow separately.
- **Extended Reference:** Duplicate small, rarely-changing fields (e.g., `authorName`) to skip `$lookup`.
- These patterns balance read speed against data duplication.

**Example:**
```js
// Bucket: 1 doc per hour of readings
{ sensorId: "s1", hour: "2026-01-10T10", readings: [22, 23, 24], count: 3 }

// Extended Reference: Order keeps customer name + ID
{ orderId: 101, customerId: "c1", customerName: "Neha", total: 999 }
```

**Hindi Summary:**
Bucket pattern mein bahut saare chhote records (jaise sensor data) ko ek time-bucket document mein group karte hain.
Outlier pattern rare bade documents ke extra data ko alag rakhta hai, aur Extended Reference mein thoda zaroori data copy kar lete hain taaki join na karna pade.
