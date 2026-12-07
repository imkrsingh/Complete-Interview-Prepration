# MF4. What is ObjectId in MongoDB and how is it generated

**Interview Answer (Simple):**
An `ObjectId` is the default 12-byte unique identifier that MongoDB automatically creates for the `_id` field of every new document if you do not provide one.
It is designed to be globally unique across distributed servers without needing a central auto-increment counter.
The 12 bytes consist of a 4-byte timestamp, a 5-byte random value unique to the machine and process, and a 3-byte incrementing counter.

**Key Points:**
- 12 bytes total (24 hexadecimal characters when converted to a string).
- First 4 bytes store the creation timestamp in seconds, so it is roughly sortable by time.
- Middle 5 bytes are a random value per machine/process; last 3 bytes are an incrementing counter.
- Automatically indexed as the primary key (`_id`) for fast lookups.

**Example:**
```js
const id = new ObjectId();
console.log(id); // e.g. ObjectId("65a1f2c4e4b0a1b2c3d4e5f6")
console.log(id.getTimestamp()); // Extracts creation Date
```

**Hindi Summary:**
`ObjectId` ek 12-byte ka unique ID hai jo MongoDB har naye document ke `_id` field mein khud generate karta hai.
Isme 4-byte timestamp, 5-byte random value aur 3-byte counter hota hai, isliye bina central server ke bhi yeh unique rehta hai.
