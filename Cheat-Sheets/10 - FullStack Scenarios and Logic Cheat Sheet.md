# ⚡ Full-Stack Scenarios & Logic — Complete Cheat Sheet (40 Q&As)

> Every single question from **Full-Stack Scenarios & Logic** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Backend and API Scenarios

### 1. [BS01. API Suddenly Became Very Slow in Production - How Do You Debug?](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS01%20-%20API%20suddenly%20became%20very%20slow%20in%20production%20-%20how%20do%20you%20debug.md)
First, I check logs, CPU, RAM, and APM metrics to see if the problem is on one server or everywhere. Next, I check if a slow database query, missing index, or a slow third-party API is blocking the request. Then I look at recent deployments or traffic spikes to find what changed. If needed, I add caching, fix the slow query, or roll back the bad release to restore speed quickly.

**Hindi Recall:** Pehle logs, CPU/RAM aur APM dashboard check karte hain ki problem DB, third-party API ya server pe hai.
Slow query milne par index add karte hain, timeout lagate hain, ya recent buggy deploy rollback kar dete hain.

### 2. [BS02. Prevent Double Payment or Duplicate Order on Double Click](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS02%20-%20Prevent%20double%20payment%20or%20duplicate%20order%20on%20double%20click.md)
On the frontend, I disable the Pay button immediately after the first click and show a loading spinner. On the backend, I use an Idempotency Key generated per checkout attempt and send it in the request header. Before charging the card or creating an order, the server checks Redis or the database to see if that key was already processed. If it was, I return the saved response instead of creating a second payment.

**Hindi Recall:** Frontend pe click ke turant baad button disable karte hain, aur backend pe `Idempotency-Key` use karte hain.
Agar same key dobara aaye toh naya payment nahi karte, bas pehle wala result wapas bhej dete hain.

### 3. [BS03. Server Crashing with Out of Memory (OOM) in Node.js](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS03%20-%20Server%20crashing%20with%20Out%20of%20Memory%20(OOM)%20in%20Node.js.md)
First, I check the crash logs and memory graphs to see if memory grows slowly over time (memory leak) or spikes suddenly on one big request. Next, I take a heap snapshot in staging or production and inspect it in Chrome DevTools to find objects that are not being garbage collected. Common causes are global arrays, unclosed timers, event listeners, or loading huge files/DB results into RAM at once. I fix the leak, use streams or pagination for large data, and set `--max-old-space-size` properly.

**Hindi Recall:** Memory dheere-dheere badh rahi hai toh memory leak hai, ya ek bade request pe spike ho raha hai.
Heap snapshot se leaked objects pakadte hain aur bade data ke liye pagination ya streams use karte hain.

### 4. [BS04. Two Users Buying the Last 1 Item in Stock at the Same Time](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS04%20-%20Two%20users%20buying%20the%20last%201%20item%20in%20stock%20at%20the%20same%20time.md)
This is a classic race condition, so checking `stock > 0` in application code is not enough because both requests can read `1` at the same time. To solve it, I handle the stock check and deduction atomically inside the database. I either use a single atomic `UPDATE` with `WHERE stock > 0`, or wrap the read-and-update in a DB transaction with `SELECT ... FOR UPDATE` row locking. That way, only one user succeeds and the second user gets an "Out of Stock" response.

**Hindi Recall:** Do log ek saath last item khareedne aayein toh race condition hoti hai.
Isse bachne ke liye DB mein atomic `UPDATE ... WHERE stock > 0` ya `FOR UPDATE` row lock use karte hain.

### 5. [BS05. Handling 10,000 Concurrent Requests or Traffic Spike](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS05%20-%20Handling%2010%2C000%20concurrent%20requests%20or%20traffic%20spike.md)
First, I put a Load Balancer in front of multiple Node.js instances so traffic spreads evenly across servers with auto-scaling. Second, I cache frequent read responses in Redis or a CDN so most requests do not hit the database. Third, I push heavy tasks like emails, PDFs, or video processing to a background queue like BullMQ or RabbitMQ. Finally, I add rate limiting and DB connection pooling so the database does not crash under load.

**Hindi Recall:** Traffic spike handle karne ke liye Load Balancer + multiple instances aur Redis caching use karte hain.
Heavy kaam queue mein bhej dete hain aur rate limiting lagate hain taaki DB overload na ho.

### 6. [BS06. Upload 500MB Video or Export 100k Rows CSV Without Crashing RAM](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS06%20-%20Upload%20500MB%20video%20or%20export%20100k%20rows%20CSV%20without%20crashing%20RAM.md)
If we load a 500MB file or 100k rows into memory at once, Node.js will run out of RAM and crash. For large uploads, the best approach is a direct-to-S3 pre-signed URL so the file never passes through our Node server, or streaming chunks directly to disk/S3 using `busboy` or `stream.pipeline`. For exporting 100k rows, I stream rows from the database using a cursor and pipe them straight into the HTTP response as CSV chunks. That keeps RAM usage flat and tiny, around a few megabytes.

**Hindi Recall:** 500MB upload ke liye S3 pre-signed URL best hai taaki file Node server pe aaye hi na.
100k CSV export ke liye DB cursor se data stream karke seedha response mein pipe karte hain, RAM crash nahi hoti.

### 7. [BS07. How to Invalidate User Session Immediately When Using JWT](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS07%20-%20How%20to%20invalidate%20user%20session%20immediately%20when%20using%20JWT.md)
JWTs are stateless, so once issued, they stay valid until they expire. To log out a user or block a stolen token immediately, I keep the Access Token very short-lived, like 5 to 15 minutes, and store the Refresh Token in Redis or the database. When the user logs out or resets their password, I delete the Refresh Token so they cannot get a new Access Token. For instant blocking of the current Access Token too, I put its `jti` (token ID) in a Redis blacklist until its expiry time.

**Hindi Recall:** JWT stateless hota hai, isliye Access Token ko short (5-15 min) rakhte hain aur Refresh Token Redis/DB mein store karte hain.
Turant logout ya block karne ke liye token ki `jti` ko Redis blacklist mein daal dete hain jab tak woh expire na ho.

### 8. [BS08. Preventing Brute Force on Login and OTP APIs](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS08%20-%20Preventing%20brute%20force%20on%20Login%20and%20OTP%20APIs.md)
To stop attackers from guessing passwords or OTPs, I apply strict rate limiting by both IP address and user email/phone number. For example, I allow only 5 failed login or OTP attempts in 15 minutes, and then lock the account or add an exponential delay. I also use short OTP expiry times like 3 to 5 minutes and invalidate the OTP after 3 wrong tries. If suspicious traffic continues, I add CAPTCHA and log alerts for security monitoring.

**Hindi Recall:** Login aur OTP brute force rokne ke liye IP aur email/phone dono par Redis rate limit lagate hain.
3-5 galat attempts ke baad temporary lock, OTP invalidate, aur zaroorat padne par CAPTCHA dikhate hain.

### 9. [BS09. One Third-Party Payment or Email API is Down - How to Handle?](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS09%20-%20One%20third-party%20payment%20or%20email%20API%20is%20down%20-%20how%20to%20handle.md)
First, I always set strict request timeouts so a hanging third-party API does not tie up all my Node.js connections. Second, I use a Circuit Breaker so if the external API keeps failing, we stop calling it for a short cooldown instead of crashing our own app. For non-blocking work like emails or SMS, I push jobs to a queue with retries and exponential backoff so they are sent automatically once the service recovers. For payments, I show a friendly error or switch to a backup payment gateway if available.

**Hindi Recall:** External API down hone par timeout aur Circuit Breaker lagate hain taaki hamara server hang na ho.
Email jaise kaam queue mein retry + backoff ke saath daalte hain, aur payment ke liye fallback gateway use karte hain.

### 10. [BS10. Zero-Downtime Deployment and Graceful Shutdown on SIGTERM](../FullStack-Scenario-Logic/Answers/01%20-%20Backend%20and%20API%20Scenarios/BS10%20-%20Zero-downtime%20deployment%20and%20graceful%20shutdown%20on%20SIGTERM.md)
During a deployment, Kubernetes or PM2 sends a `SIGTERM` signal before killing the old server. In my app, I listen for `SIGTERM`, stop accepting new HTTP requests, and let in-flight requests finish cleanly. At the same time, my `/health` endpoint returns unhealthy so the Load Balancer stops routing new traffic to the old instance. Once active requests finish, I close database and Redis connections and exit with code 0, while new instances are already serving traffic.

**Hindi Recall:** Deploy ke waqt `SIGTERM` aane par `server.close()` se naye requests band karte hain aur chal rahe requests complete hone dete hain.
Phir DB aur Redis close karke exit karte hain, jabki Load Balancer naye instances par traffic bhej deta hai — zero downtime!

## 02 - Database and Caching Scenarios

### 11. [DS01. MongoDB or SQL query is slow even after adding an index](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS01%20-%20MongoDB%20or%20SQL%20query%20is%20slow%20even%20after%20adding%20an%20index.md)
First, I run `EXPLAIN` (or `.explain("executionStats")` in MongoDB) to see if the database is actually using the index or still doing a full table scan.
Often the index is ignored because of functions on the column, type mismatches, leading wildcards like `%abc`, or wrong column order in a compound index.
If the index is used and it is still slow, I check if the query is returning too many rows or fetching huge fields, and add pagination plus projection (`SELECT` only needed columns).
Finally, I check for lock contention, cold cache, or outdated table statistics (`ANALYZE`).

**Hindi Recall:** Index lagane ke baad bhi query slow hai toh sabse pehle `EXPLAIN` chalake dekho ki index use ho raha hai ya nahi.
Zyadatar compound index ka order galat hota hai, ya column pe function laga hota hai, ya bahut zyada rows fetch ho rahi hoti hain.

### 12. [DS02. Choosing between MongoDB and PostgreSQL for a new project](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS02%20-%20Choosing%20between%20MongoDB%20and%20PostgreSQL%20for%20a%20new%20project.md)
I start by looking at the data structure and consistency needs of the project.
If the data is structured, has many relationships (joins), and needs strict ACID transactions like payments or orders, I choose PostgreSQL.
If the data schema changes frequently, is deeply nested (like product catalogs or logs), and needs fast horizontal scaling, I choose MongoDB.
In many real apps, PostgreSQL with `JSONB` gives the best of both worlds unless we specifically need MongoDB's sharding.

**Hindi Recall:** Agar data structured hai, joins aur strict transactions chahiye (jaise payments/orders), toh PostgreSQL best hai.
Agar schema baar-baar change hota hai aur nested documents store karne hain (jaise catalog/logs), toh MongoDB choose karo.

### 13. [DS03. Redis went down in production - should the app crash](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS03%20-%20Redis%20went%20down%20in%20production%20-%20should%20the%20app%20crash.md)
No, the app should not crash if Redis is used only as a cache or rate-limit store.
I wrap Redis calls in `try/catch` with short timeouts and fall back gracefully to the primary database.
To protect the database from sudden traffic spikes while Redis is down, I add a circuit breaker and an in-memory fallback cache for hot keys.
However, if Redis holds critical state like active job queues or distributed locks, I log alerts and fail only those specific endpoints safely.

**Hindi Recall:** Redis sirf cache hai toh uske down hone par app crash nahi honi chahiye, `try/catch` aur short timeout lagake DB pe fallback karo.
Saath mein circuit breaker ya chhota in-memory cache rakho taaki saara load ekdum se database par na gire.

### 14. [DS04. Data updated in DB but user still sees old data (Cache Stale)](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS04%20-%20Data%20updated%20in%20DB%20but%20user%20still%20sees%20old%20data%20(Cache%20Stale).md)
This happens because the database was updated, but the old value is still sitting in Redis.
To fix it, I use the cache-aside pattern and explicitly delete (`DEL`) the cache key right after the database update succeeds.
I also always set a reasonable TTL (time-to-live) as a safety net so stale data eventually expires even if a delete fails.
For high-concurrency updates, deleting the key instead of overwriting it avoids race conditions where an older write overwrites a newer one.

**Hindi Recall:** Jab DB update ho jaye aur user ko purana data dikhe, iska matlab cache invalidate nahi hua.
Solution simple hai: pehle DB update karo, phir `redis.del()` se cache key delete kar do, aur har key par safety ke liye TTL lagao.

### 15. [DS05. Database connections maxed out (Too many connections error)](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS05%20-%20Database%20connections%20maxed%20out%20(Too%20many%20connections%20error).md)
First, I check for connection leaks where code opens a new DB client per request or forgets to close/release it in error paths.
Second, I make sure the app uses a properly sized connection pool rather than creating connections on the fly.
If we have many app instances or serverless functions, I put a connection pooler like PgBouncer or RDS Proxy in front of the database.
Finally, I find and kill slow or idle-in-transaction queries that are holding connections open too long.

**Hindi Recall:** "Too many connections" tab aata hai jab code connections leak kar raha ho ya har server bahut bada pool khol le.
Single shared connection pool use karo, slow/idle queries band karo, aur zyada servers hon toh PgBouncer lagao.

### 16. [DS06. Fixing N+1 query problem in an Orders + Users API](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS06%20-%20Fixing%20N%2B1%20query%20problem%20in%20an%20Orders%20%2B%20Users%20API.md)
An N+1 problem happens when I run 1 query to fetch N orders, and then loop over them to run N separate queries to fetch each order's user.
To fix it in SQL, I use a `JOIN` to get orders and users in a single query, or use `WHERE id IN (...)` to batch-fetch all users in 1 extra query.
In ORMs like Prisma, Sequelize, or Mongoose, I use eager loading (`include`, `populate`) or `DataLoader` for GraphQL.
I catch N+1 issues early by enabling query logging in development and checking query counts per request.

**Hindi Recall:** N+1 problem matlab pehle 100 orders ke liye 1 query, phir loop mein har order ke user ke liye 100 alag queries chalana.
Isko fix karne ke liye SQL `JOIN`, `WHERE id IN (...)` batching, ya ORM ka `include`/`populate` use karo.

### 17. [DS07. Designing URL Shortener or Rate Limiter in Interview](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS07%20-%20Designing%20URL%20Shortener%20or%20Rate%20Limiter%20in%20Interview.md)
For a URL shortener, I generate a unique 6–7 character Base62 short code from an auto-increment ID or counter, store the mapping in a database, and cache hot URLs in Redis for fast `302` redirects.
For a rate limiter, I use Redis with a sliding window or token bucket algorithm keyed by `userId` or `IP` to allow e.g. 100 requests per minute.
I run the Redis increment and expire atomically (using a Lua script or pipeline) so concurrent requests don't cause race conditions.
When the limit is exceeded, I return HTTP `429 Too Many Requests` with a `Retry-After` header.

**Hindi Recall:** URL Shortener mein unique ID ko Base62 mein convert karke DB + Redis mein rakhte hain taaki redirect super fast ho.
Rate Limiter mein Redis ke atomic `INCR` + `EXPIRE` se request count track karte hain aur limit cross hone par `429` bhejte hain.

### 18. [DS08. Handling Deadlocks or Transaction Failures Safely](../FullStack-Scenario-Logic/Answers/02%20-%20Database%20and%20Caching%20Scenarios/DS08%20-%20Handling%20Deadlocks%20or%20Transaction%20Failures%20Safely.md)
A deadlock happens when two transactions wait on each other's locks, so the database aborts one of them to break the cycle.
To prevent deadlocks, I keep transactions as short as possible and always lock rows or tables in the same consistent order across the codebase.
When a deadlock or serialization failure still happens, I catch that specific error code and retry the whole transaction with exponential backoff and jitter.
I also make sure the operation is idempotent (using an idempotency key or unique constraint) so retries never double-charge or duplicate data.

**Hindi Recall:** Deadlock tab hota hai jab do transactions ek dusre ke lock ka wait karti hain.
Isse bachne ke liye transactions chhoti rakho, locks hamesha same order mein lo, aur deadlock error aane par backoff ke saath retry karo.

## 03 - Frontend and Full-Stack Scenarios

### 19. [FS01. CORS error works in Postman but fails in Browser - why and how to fix](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS01%20-%20CORS%20error%20works%20in%20Postman%20but%20fails%20in%20Browser%20-%20why%20and%20how%20to%20fix.md)
CORS (Cross-Origin Resource Sharing) is a security rule enforced only by web browsers, not by Postman or cURL. When your React app on `localhost:3000` calls an API on `localhost:5000`, the browser blocks it unless the server sends `Access-Control-Allow-Origin`. To fix this, configure the `cors` middleware on the backend to allow your specific frontend domain, and set `credentials: true` if you send cookies.

**Hindi Recall:** CORS sirf browser ka security check hai, isliye Postman me API chalti hai par browser me block ho jati hai.
Fix karne ke liye backend me `cors` middleware lagao aur apna frontend URL whitelist karo.

### 20. [FS02. Access Token expired mid-request - silent refresh without logging out user](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS02%20-%20Access%20Token%20expired%20mid-request%20-%20silent%20refresh%20without%20logging%20out%20user.md)
When an access token expires, the API returns a `401 Unauthorized` error. Instead of logging the user out, we use an Axios response interceptor to catch that `401`, call `/auth/refresh` using the HttpOnly refresh token, and retry the original failed request with the new token. If multiple requests fail at the same time, we queue them so the refresh API is only called once.

**Hindi Recall:** Agar request ke beech access token expire ho jaye, toh Axios interceptor `401` pakad kar silently `/auth/refresh` call karta hai.
Naya token milne ke baad failed request automatically retry ho jati hai aur user logout nahi hota.

### 21. [FS03. React page re-rendering too many times and lagging - how to fix](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS03%20-%20React%20page%20re-rendering%20too%20many%20times%20and%20lagging%20-%20how%20to%20fix.md)
Too many re-renders usually happen when parent state updates too often, context values change on every render, or heavy calculations run inside the render body. First, I profile the page using React DevTools Profiler to see which component is rendering and why. Then I move state down to smaller child components, wrap expensive calculations in `useMemo`, stabilize callbacks with `useCallback`, and use `React.memo` on heavy pure components.

**Hindi Recall:** Jab parent state ya context baar-baar change hota hai toh poora React page re-render hoke lag karne lagta hai.
Ise fix karne ke liye React DevTools Profiler se check karo, state ko neeche shift karo, aur `useMemo`/`useCallback` use karo.

### 22. [FS04. Search bar firing 20 API calls while typing - Debounce + AbortController](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS04%20-%20Search%20bar%20firing%2020%20API%20calls%20while%20typing%20-%20Debounce%20%2B%20AbortController.md)
If an API call fires on every keystroke, it overloads the server and causes race conditions where older slow responses overwrite newer ones. To fix this, we debounce the input by 300–500ms so the API only fires after the user pauses typing. We also pass an `AbortController` signal to `fetch` so any previous in-flight request gets cancelled when a new search starts.

**Hindi Recall:** Har keystroke par API call hone se server load badhta hai aur purana response naye ko overwrite kar sakta hai.
Isliye 400ms ka debounce lagao aur `AbortController` se purani pending request ko cancel kar do.

### 23. [FS05. Where to store JWT in Frontend (localStorage vs HttpOnly Cookie)](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS05%20-%20Where%20to%20store%20JWT%20in%20Frontend%20(localStorage%20vs%20HttpOnly%20Cookie).md)
`localStorage` is easy to use, but any JavaScript running on your page—including malicious XSS scripts—can read it and steal the token. An `HttpOnly` cookie cannot be accessed by JavaScript at all, making it much safer against XSS attacks. Because cookies are sent automatically, we protect against CSRF by setting `SameSite=Lax` or `Strict` along with `Secure: true` over HTTPS.

**Hindi Recall:** `localStorage` me JWT rakhna risky hai kyunki XSS attack se koi bhi JS script token chura sakti hai.
`HttpOnly` cookie JS se read nahi ho sakti, isliye `Secure` aur `SameSite` flags ke saath cookie me rakhna sabse safe hai.

### 24. [FS06. User sees blank screen or stale React build after new deployment](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS06%20-%20User%20sees%20blank%20screen%20or%20stale%20React%20build%20after%20new%20deployment.md)
This happens because the user's browser has cached the old `index.html`, which points to old hashed JS chunk files (`main.abc123.js`) that no longer exist on the server after the new deploy. When the browser tries to load the missing JS file, the server returns 404 or HTML, causing a blank white screen. To fix it, never cache `index.html` (`Cache-Control: no-cache`), while keeping long-term caching on hashed assets, and add an Error Boundary to auto-reload on chunk errors.

**Hindi Recall:** Naye deploy ke baad agar browser purana `index.html` cache kar le, toh wo purani JS files dhundhta hai jo delete ho chuki hain aur blank screen aati hai.
Fix karne ke liye `index.html` par `no-cache` lagao aur chunk load fail hone par Error Boundary se page reload kara do.

### 25. [FS07. Real-time Chat or Notification across multiple Node servers](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS07%20-%20Real-time%20Chat%20or%20Notification%20across%20multiple%20Node%20servers.md)
A single Node server keeps WebSocket connections in its own RAM, so if User A is on Server 1 and User B is on Server 2, Server 1 cannot directly emit a message to User B. To solve this, we connect all Node servers to a central Redis Pub/Sub using `@socket.io/redis-adapter`. When Server 1 emits an event, Redis broadcasts it to all other Node servers so Server 2 delivers it to User B.

**Hindi Recall:** Multiple Node servers hone par har server ke paas apne alag WebSocket connections hote hain, isliye ek server dusre ke user ko message nahi bhej pata.
Solution ke liye Redis Pub/Sub (`@socket.io/redis-adapter`) use karte hain jo saare servers ko sync me rakhta hai.

### 26. [FS08. Handling File Upload directly to S3 (Presigned URLs) from React](../FullStack-Scenario-Logic/Answers/03%20-%20Frontend%20and%20Full-Stack%20Scenarios/FS08%20-%20Handling%20File%20Upload%20directly%20to%20S3%20(Presigned%20URLs)%20from%20React.md)
Uploading large files through your Node server wastes bandwidth, memory, and blocks the server. Instead, React asks the Node backend for a short-lived S3 Presigned URL, which is a temporary permission link. React then uploads the file directly to S3 using a `PUT` request, and finally notifies the backend to save the file key in the database.

**Hindi Recall:** Badi files ko Node server ke through S3 bhejne se server slow aur heavy ho jata hai.
Isliye backend se 60-second ka Presigned URL lo aur React se file ko seedha S3 par `PUT` request se upload kar do.

## 04 - Git, Docker and DevOps Scenarios

### 27. [GS1. Pushed .env or secret key to GitHub by mistake - what do you do](../FullStack-Scenario-Logic/Answers/04%20-%20Git%2C%20Docker%20and%20DevOps%20Scenarios/GS01%20-%20Pushed%20.env%20or%20secret%20key%20to%20GitHub%20by%20mistake%20-%20what%20do%20you%20do.md)
First, I immediately rotate or revoke the exposed key because once it hits GitHub, I treat it as compromised. Next, I remove `.env` from git tracking, add it to `.gitignore`, and rewrite the git history using `git filter-repo` or BFG so the secret is gone from past commits. Finally, I force-push the cleaned branch and inform the team to re-clone or rebase.

**Hindi Recall:** Sabse pehle leaked key ko revoke aur rotate karo kyunki git history se hatane mein time lagta hai. Phir `.env` ko `.gitignore` mein daal kar `git filter-repo` se purani history clean karo aur force push kar do.

### 28. [GS2. Committed to main instead of feature branch (or bad commit pushed)](../FullStack-Scenario-Logic/Answers/04%20-%20Git%2C%20Docker%20and%20DevOps%20Scenarios/GS02%20-%20Committed%20to%20main%20instead%20of%20feature%20branch%20(or%20bad%20commit%20pushed).md)
If I committed locally to `main` and haven't pushed yet, I create a new feature branch from the current state, then reset `main` back to `origin/main`. If a bad commit is already pushed to a shared branch like `main`, I never rewrite history; instead I use `git revert` to safely create a new commit that undoes the changes. That keeps team history clean and safe.

**Hindi Recall:** Agar push nahi kiya hai toh naya feature branch bana kar `main` ko `origin/main` pe reset kar do. Agar push ho chuka hai toh `git revert` use karo taaki shared history kharab na ho.

### 29. [GS3. App works on my machine but fails inside Docker container](../FullStack-Scenario-Logic/Answers/04%20-%20Git%2C%20Docker%20and%20DevOps%20Scenarios/GS03%20-%20App%20works%20on%20my%20machine%20but%20fails%20inside%20Docker%20container.md)
This usually happens because of environment differences between my laptop and the container. First, I check container logs and shell into the container to inspect environment variables, missing system libraries, or wrong file paths like case-sensitive imports on Linux. I also verify that the app listens on `0.0.0.0` instead of `localhost` and uses exact dependency versions from lockfiles.

**Hindi Recall:** Local aur Docker environment alag hote hain—jaise missing env vars, Linux case-sensitivity, ya `localhost` binding. Logs check karke container ke andar shell se env aur ports verify karo, aur app ko `0.0.0.0` pe listen karwao.

### 30. [GS4. Docker image is 1.2GB and slow to deploy - how to shrink it](../FullStack-Scenario-Logic/Answers/04%20-%20Git%2C%20Docker%20and%20DevOps%20Scenarios/GS04%20-%20Docker%20image%20is%201.2GB%20and%20slow%20to%20deploy%20-%20how%20to%20shrink%20it.md)
To shrink a 1.2GB image, I switch from a heavy base image like `node:18` to `node:18-alpine` or `slim`, and use a multi-stage build. In the first stage I install all dependencies and build the app, and in the second stage I copy only the build output and production dependencies. I also add a `.dockerignore` file so `node_modules`, `.git`, and logs are never copied into the image.

**Hindi Recall:** Image chhoti karne ke liye `alpine` base image aur multi-stage build use karo taaki sirf production code aur `dist` final image mein jaye. Saath hi `.dockerignore` mein `node_modules` aur `.git` zaroor daalo.

### 31. [GS5. Container keeps restarting (CrashLoop) - how do you debug](../FullStack-Scenario-Logic/Answers/04%20-%20Git%2C%20Docker%20and%20DevOps%20Scenarios/GS05%20-%20Container%20keeps%20restarting%20(CrashLoop)%20-%20how%20do%20you%20debug.md)
When a container keeps restarting, I first check the logs of the crashed instance and inspect its exit code. Exit code `137` usually means Out Of Memory (OOMKilled), while exit code `1` means an application error like a missing env var or failed DB connection. If it crashes too fast to exec into, I override the entrypoint with `sh` to test the startup command manually.

**Hindi Recall:** Sabse pehle `logs --previous` aur exit code check karo—`137` matlab memory kam padi (OOMKilled) aur `1` matlab app crash hui. Agar container turant band ho raha hai toh entrypoint override karke manually start command chalao.

### 32. [GS6. Handling Merge Conflict in a busy team PR](../FullStack-Scenario-Logic/Answers/04%20-%20Git%2C%20Docker%20and%20DevOps%20Scenarios/GS06%20-%20Handling%20Merge%20Conflict%20in%20a%20busy%20team%20PR.md)
When my PR has merge conflicts, I fetch the latest `main` branch and merge or rebase it into my feature branch locally. Then I open the conflicted files in VS Code, review both changes carefully, and talk to the teammate if I'm unsure whose logic should stay. After resolving, I run tests to make sure nothing broke, commit, and push to update the PR.

**Hindi Recall:** Conflict aane par local mein `origin/main` fetch karke apne feature branch mein merge ya rebase karo. Editor mein dono changes dhyan se dekho, zaroorat ho toh teammate se confirm karo, aur test chalane ke baad hi push karo.

## 05 - JavaScript Logic and Coding Problems

### 33. [LC1. Two Sum Problem (using Map in O(n))](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC01%20-%20Two%20Sum%20Problem%20(using%20Map%20in%20O(n)).md)
Instead of using two nested loops in O(n²), I use a `Map` to store each number and its index as I loop through the array once. For every number, I calculate `complement = target - num` and check if that complement already exists in the `Map`. If it does, I immediately return both indices; otherwise I save the current number and its index in the `Map`.

**Hindi Recall:** Do nested loops (`O(n²)`) ke bajaye ek `Map` use karo jo har number aur uska index store kare. Har step par `target - num` check karo—agar `Map` mein mil gaya toh dono indices return kar do.

### 34. [LC2. Anagram Check and First Non-Repeating Character](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC02%20-%20Anagram%20Check%20and%20First%20Non-Repeating%20Character.md)
For both problems, I use a frequency object to count character occurrences in `O(n)` time. For an anagram check, I return `false` if lengths differ, count characters of the first string, and subtract using the second string. For the first non-repeating character, I count all characters in one pass and then return the first character whose count is `1`.

**Hindi Recall:** Dono questions mein character frequency object (`O(n)`) use hota hai. Anagram mein ek string se count badhao aur doosri se ghatao; first unique ke liye doosre pass mein pehla `count === 1` wala character return karo.

### 35. [LC3. Group Array of Objects by Key (without lodash)](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC03%20-%20Group%20Array%20of%20Objects%20by%20Key%20(without%20lodash).md)
I use `Array.prototype.reduce()` starting with an empty object `{}` as the accumulator. For each item in the array, I read the value of the target key, create an empty array under that key if it doesn't exist yet, and push the item into it. In modern Node.js (Node 21+) or modern browsers, I can also mention `Object.groupBy()`.

**Hindi Recall:** `reduce()` aur ek empty object `{}` use karke `O(n)` mein grouping ho jaati hai. Har item ki key check karo—agar array nahi bana hai toh banao aur item push kar do.

### 36. [LC4. Write a Custom Debounce Function from Scratch](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC04%20-%20Write%20a%20Custom%20Debounce%20Function%20from%20Scratch.md)
Debounce ensures a function only runs after the user stops triggering it for a set delay, like in a search input. Inside my `debounce` wrapper, I keep a `timer` variable in a closure. Every time the returned function is called, I call `clearTimeout(timer)` to cancel the previous timer and start a new `setTimeout` that invokes the original function with `apply(this, args)`.

**Hindi Recall:** Debounce mein closure ke andar ek `timer` rakhte hain. Jab bhi function dubara call hota hai, purana timer `clearTimeout` se cancel karke naya `setTimeout` set kar dete hain taaki sirf aakhri call chale.

### 37. [LC5. Retry an Async API Call N Times on Failure](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC05%20-%20Retry%20an%20Async%20API%20Call%20N%20Times%20on%20Failure.md)
I write an `async` helper that loops up to `retries` times and wraps the async function call inside a `try/catch` block. If it succeeds, I return the result immediately. If it fails and attempts remain, I wait briefly (optionally with exponential backoff) and try again; if all attempts fail, I throw the last error.

**Hindi Recall:** Ek `for` loop aur `try/catch` use karke `N` times retry karte hain. Fail hone par thoda wait (backoff) karke dubara try karte hain, aur aakhri attempt bhi fail ho toh error throw kar dete hain.

### 38. [LC6. Deep Clone an Object (handling nested objects and arrays)](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC06%20-%20Deep%20Clone%20an%20Object%20(handling%20nested%20objects%20and%20arrays).md)
If an input is a primitive or `null`, I return it directly as the base case. Otherwise, I create a new array if `Array.isArray(obj)` is true, or a new plain object `{}`, and recursively call `deepClone` on every key or element. I can also mention `structuredClone()` as the built-in browser/Node solution, while recursion handles custom cases.

**Hindi Recall:** Recursion se deep clone karte hain: agar value primitive ya `null` hai toh wahi return karo, warna array ya object bana kar har property ko recursively copy karo. Modern JS mein `structuredClone()` bhi built-in milta hai.

### 39. [LC7. Tricky JavaScript Output (this, Closures, Promises, ==)](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC07%20-%20Tricky%20JavaScript%20Output%20(this%2C%20Closures%2C%20Promises%2C%20%3D%3D).md)
Most tricky JS output questions test four core rules: event loop priority, closures, `this` binding, and loose equality coercion. Microtasks like `Promise.then` always run before macrotasks like `setTimeout`. Loops with `var` share one function-scoped variable across closures, whereas `let` creates a fresh block-scoped binding per iteration.

**Hindi Recall:** Event loop mein pehle sync code, phir `Promise` (microtask), aur last mein `setTimeout` (macrotask) chalta hai. `var` loop mein ek hi reference share karta hai jabki `let` har iteration mein naya scope banata hai.

### 40. [LC8. Rate Limiter or In-Memory LRU Cache Logic in JS](../FullStack-Scenario-Logic/Answers/05%20-%20JavaScript%20Logic%20and%20Coding%20Problems/LC08%20-%20Rate%20Limiter%20or%20In-Memory%20LRU%20Cache%20Logic%20in%20JS.md)
In JavaScript, `Map` preserves insertion order, which makes building an `O(1)` LRU Cache very clean. On `get(key)`, if the key exists, I delete it and re-insert it so it moves to the most-recently-used end. On `put(key, val)`, I update or insert the key, and if `map.size > capacity`, I evict the oldest item using `map.keys().next().value`.

**Hindi Recall:** JS ka `Map` insertion order yaad rakhta hai, isliye `O(1)` LRU Cache banana aasan hai. Jab bhi koi key access ya update ho, use delete karke dubara set karo; capacity full hone par `Map` ka pehla key delete kar do.

