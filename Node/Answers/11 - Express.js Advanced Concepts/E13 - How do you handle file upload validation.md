# E13. How do you handle file upload validation?

**Interview Answer (Simple):**
When accepting file uploads with Multer, we never trust the filename or MIME type sent by the client.
First, we set a strict file size limit and check both the file extension and MIME type against an allowlist.
For real security, we inspect the file's magic bytes (actual file signature) to make sure a renamed script isn't pretending to be an image.
Finally, we rename the file with a safe random name and store it outside the public folder or in cloud storage like S3.

**Key Points:**
- Set `limits: { fileSize }` in Multer and return `413` if a file is too large.
- Whitelist allowed extensions and MIME types (never rely on a blocklist).
- Verify real file content using magic bytes (e.g., the `file-type` package).
- Generate safe filenames (UUID/timestamp) to block path traversal (`../`) attacks.
- Store uploads outside web root or in S3, and re-encode images (e.g., with `sharp`) to strip hidden payloads.

**Hindi Summary:**
File upload mein client ke MIME type aur extension par kabhi bharosa nahi karte — size limit, allowlist aur magic bytes check lagate hain.
File ka naam sanitize ya random UUID rakhte hain taaki path traversal attack na ho sake.
Files ko public folder ke bahar ya S3 mein store karte hain, aur images ko `sharp` se re-encode karna best practice hai.
