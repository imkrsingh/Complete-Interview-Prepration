# E10. How do you handle large request payloads?

**Interview Answer (Simple):**
The golden rule for large payloads is to never load the whole request into server memory at once.
For JSON requests, we set a strict size limit on `express.json({ limit: '1mb' })` and return a `413 Payload Too Large` error if exceeded.
For large file uploads, we stream files straight to disk or cloud storage like S3, or let the client upload directly using a presigned URL.
If the request triggers heavy work like CSV imports, we save a job in a background queue and return `202 Accepted` right away.

**Key Points:**
- Set explicit limits on `express.json()` and `express.urlencoded()` (default is 100kb).
- Return HTTP `413` when a payload exceeds the allowed size limit.
- Stream file uploads instead of buffering them in RAM; use S3 presigned URLs for big files.
- Limit array sizes in JSON bodies so small payloads cannot trigger huge DB queries.
- Offload heavy imports to background queues and stream large export responses.

**Hindi Summary:**
Bade payload ko kabhi ek saath server ki memory (RAM) mein load nahi karna chahiye.
JSON par `limit` lagao aur limit cross hone par `413` error do; badi files ko stream karo ya S3 presigned URL se direct upload karao.
Agar processing heavy ho (jaise bada CSV import), to kaam background queue mein daal kar turant `202 Accepted` return karo.
