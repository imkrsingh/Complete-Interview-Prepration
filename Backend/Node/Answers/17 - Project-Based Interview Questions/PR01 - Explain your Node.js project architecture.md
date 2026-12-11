# PR1. Explain your Node.js project architecture.

**Interview Answer (Simple):**
In my project, we follow a clean layered architecture: Routes, Middlewares, Controllers, Services, and Models.
Each layer has one clear job, so HTTP handling stays separate from business logic and database queries.
We also split `app.js` for Express setup and `server.js` for starting the server and connecting to the database.
This keeps the code easy to read, test, and scale as new features are added.

**Key Points:**
- **Routes & Middlewares:** Define endpoints and run auth, validation, and rate limiting.
- **Controllers:** Read `req`, call the service, and send the JSON response.
- **Services:** Handle all business logic, calculations, and transactions.
- **Models:** Define MongoDB schemas, indexes, and data rules.
- **App Split:** Keeping `app.js` separate from `server.js` makes API testing simple.

**Example:**
```text
src/routes/       -> API endpoints + middlewares
src/controllers/  -> Handle req and res only
src/services/     -> Business rules & DB calls
src/models/       -> Mongoose schemas & indexes
```

**Hindi Summary:**
Mere project mein layered architecture use hota hai: Routes, Middlewares, Controllers, Services aur Models.
Controller sirf request aur response sambhalta hai, main business logic Service mein hoti hai, aur database rules Model mein rehte hain.
`app.js` aur `server.js` alag rakhne se testing aur startup management dono clean rehte hain.
