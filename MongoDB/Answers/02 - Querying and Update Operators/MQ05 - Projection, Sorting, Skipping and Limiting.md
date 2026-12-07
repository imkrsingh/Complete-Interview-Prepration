# MQ5. Projection, Sorting, Skipping and Limiting

**Interview Answer (Simple):**
Projection lets you choose which fields to include or exclude in the query result, reducing network payload and improving performance.
Sorting orders the results using `.sort()`, where `1` means ascending and `-1` means descending.
Skipping and limiting use `.skip()` and `.limit()` to jump over a number of documents and cap the result size, which is the standard way to implement pagination.

**Key Points:**
- Projection: Second argument to `find(filter, projection)` (`1` to include, `0` to exclude).
- You cannot mix `1` and `0` in the same projection, except to exclude `_id: 0`.
- `.sort({ field: 1 })` sorts ascending; `-1` sorts descending.
- `.skip(n).limit(m)` is used for pagination (note: large `skip` values can be slow).

**Example:**
```js
db.posts
  .find({ published: true }, { title: 1, views: 1, _id: 0 })
  .sort({ views: -1 })
  .skip(10)
  .limit(5);
```

**Hindi Summary:**
Projection se hum decide karte hain ki query mein kaunse fields wapas chahiye (`1` include, `0` exclude), jisse data transfer kam hota hai.
`.sort()` data ko order karta hai aur `.skip()` + `.limit()` milkar pagination implement karne ke kaam aate hain.
