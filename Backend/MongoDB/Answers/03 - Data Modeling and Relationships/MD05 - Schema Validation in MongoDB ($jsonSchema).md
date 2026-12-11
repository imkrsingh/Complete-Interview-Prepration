# MD5. Schema Validation in MongoDB ($jsonSchema)

**Interview Answer (Simple):**
Even though MongoDB is schema-flexible, you can enforce rules on a collection using `$jsonSchema` validation. It checks data types, required fields, and value ranges right inside the database whenever you insert or update a document. If a document breaks the rules, MongoDB rejects the write with a validation error.

**Key Points:**
- Enforced at the database level using `validator: { $jsonSchema: { ... } }`.
- Supports `required`, `bsonType`, `minimum`, `maximum`, `enum`, and `pattern`.
- `validationLevel`: `"strict"` (all writes) or `"moderate"` (only valid docs checked on update).
- `validationAction`: `"error"` (reject write) or `"warn"` (log warning only).

**Example:**
```js
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["email", "age"],
      properties: { age: { bsonType: "int", minimum: 18 } }
    }
  }
});
```

**Hindi Summary:**
MongoDB flexible hai, lekin `$jsonSchema` laga kar hum database level par rules set kar sakte hain — jaise kaunsi field required hai ya age 18 se kam na ho.
Agar galat data insert ya update hoga, toh MongoDB khud error dekar usse rok dega.
