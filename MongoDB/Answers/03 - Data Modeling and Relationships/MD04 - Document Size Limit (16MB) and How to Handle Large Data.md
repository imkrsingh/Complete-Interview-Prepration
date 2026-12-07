# MD4. Document Size Limit (16MB) and How to Handle Large Data

**Interview Answer (Simple):**
Every MongoDB document has a strict maximum size limit of 16MB, including all its fields and nested arrays. This limit exists so a single document does not eat up too much RAM or network bandwidth. If you need to store large files like videos or PDFs, you can use GridFS, which splits the file into small 255KB chunks. For large growing arrays like comments or logs, you should move them into a separate referenced collection instead of embedding.

**Key Points:**
- **16MB BSON limit:** Protects memory and keeps queries fast.
- **GridFS:** Splits files larger than 16MB into `fs.files` and `fs.chunks` (255KB each).
- **Separate collection:** Move unbounded arrays (logs, comments) out of the parent doc.
- **Cloud storage:** For images/videos in production, storing them in S3/Cloudinary and saving only the URL in MongoDB is often best.

**Example:**
```js
// Instead of embedding 100,000 comments in a Post:
// Post doc:  { _id: "p1", title: "Hello" }
// Comment doc: { postId: "p1", text: "Nice post!", createdAt: new Date() }
```

**Hindi Summary:**
MongoDB mein ek document maximum 16MB ka hi ho sakta hai, taaki RAM aur network par zyada load na pade.
Badi files ke liye GridFS (ya S3 mein rakh ke URL save karna) use karte hain, aur badhte hue arrays ko alag collection mein shift kar dete hain.
