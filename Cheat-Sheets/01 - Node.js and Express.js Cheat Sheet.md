# ⚡ Node.js & Express.js — Complete Cheat Sheet (209 Q&As)

> Every single question from **Node.js & Express.js** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Node.js Fundamentals

### 1. [Q1. What is Node.js?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q01%20-%20What%20is%20Node.js.md)
Node.js is a JavaScript runtime—meaning an environment that lets us run JavaScript outside the browser, usually on a server.
It uses Google Chrome's fast V8 engine to run JavaScript code directly on your computer or server.
Instead of waiting around for slow tasks like reading files or database queries, it keeps serving other requests right away.
That is why it is so popular for building fast APIs and real-time apps.

**Hindi Recall:** Node.js ek JavaScript runtime hai jo JS ko browser ke bahar server par chalane deta hai.
Ye Chrome ke fast V8 engine par chalta hai aur bina ruke ek saath kai requests handle karta hai.
Dhyan rakhein: Node.js koi language ya framework nahi hai, sirf JS chalane ka environment hai.

### 2. [Q2. Is Node.js single-threaded or multi-threaded?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q02%20-%20Is%20Node.js%20single-threaded%20or%20multi-threaded.md)
Our JavaScript code in Node.js runs on a single main thread, which means one JavaScript task runs at a time.
However, Node.js is not completely single-threaded behind the scenes because it uses a helper library called `libuv`.
When there is a slow task like reading a file or encrypting a password, Node sends it to background worker threads so the main thread stays free for new users.

**Hindi Recall:** Humara JavaScript code ek hi main thread par chalta hai, ek time par ek kaam.
Lekin Node.js andar se background threads (`libuv`) use karta hai taaki file reading ya crypto jaise kaam main thread ko block na karein.
Agar heavy CPU calculation karni ho, to Worker Threads ya Cluster use karte hain.

### 3. [Q3. How does Node.js handle asynchronous operations?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q03%20-%20How%20does%20Node.js%20handle%20asynchronous%20operations.md)
Asynchronous means Node.js does not wait for a slow task to finish before moving to the next line of code.
When it sees a slow task like a file read, timer, or database call, it hands that job to the background system and moves on right away.
Once the background work finishes, its callback or Promise result waits in a queue.
The Event Loop constantly checks that queue and runs the finished callbacks on the main thread one by one.

**Hindi Recall:** Node.js slow kaam (jaise file read ya DB call) ko background mein bhej deta hai aur turant next line par badh jata hai.
Kaam poora hone par callback queue mein aata hai aur Event Loop use main thread par run kar deta hai.

### 4. [Q4. What is Non-blocking I/O?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q04%20-%20What%20is%20Non-blocking%20I-O.md)
I/O stands for Input/Output—tasks where our app waits on external things like reading files, querying a database, or calling another API.
Non-blocking I/O means Node.js does not pause the program while waiting for those tasks to complete.
Instead, it starts the task, registers what code should run when the result arrives, and immediately keeps serving other requests.

**Hindi Recall:** I/O ka matlab file read, database query ya network call hota hai.
Non-blocking I/O mein Node.js inke complete hone ka wait nahi karta, balki aage ka code chalata rehta hai aur result aane par callback run karta hai.
Server routes mein `readFileSync` jaise blocking functions use nahi karne chahiye.

### 5. [Q5. What is the difference between dependencies and devDependencies?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q05%20-%20Difference%20between%20dependencies%20and%20devDependencies.md)
Both are sections inside `package.json` that list packages our project installs, but they are used at different stages.
`dependencies` are packages our app actually needs to run in production for live users, such as Express or Mongoose.
`devDependencies` are helper tools we only use while building, formatting, or testing the code locally, like Nodemon, ESLint, or Jest.

**Hindi Recall:** `dependencies` wo packages hain jo live production server par app chalane ke liye zaroori hote hain, jaise Express ya Mongoose.
`devDependencies` sirf coding aur testing ke time kaam aate hain, jaise Nodemon ya Jest, aur production deploy mein skip kiye ja sakte hain.

### 6. [Q6. What is the node_modules folder?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q06%20-%20What%20is%20the%20node_modules%20folder.md)
`node_modules` is the folder where `npm` (or yarn/pnpm) downloads and stores all the external packages your project uses.
It holds the libraries you installed plus all the smaller helper packages that those libraries depend on.
Because it easily grows very large, we never push it to Git—any developer can recreate it anytime by running `npm install`.

**Hindi Recall:** `node_modules` ek folder hai jisme `npm install` chalane par project ke saare packages aur unke sub-packages download hote hain.
Ye folder bahut bada hota hai, isliye ise `.gitignore` mein daalte hain aur Git par push nahi karte.
Zaroorat padne par ise kabhi bhi delete karke `npm install` se dobara banaya ja sakta hai.

### 7. [Q7. How does error handling work in Node.js?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q07%20-%20How%20does%20error%20handling%20work%20in%20Node.js.md)
In Node.js, we handle errors differently depending on whether the code is synchronous or asynchronous.
For regular synchronous code and `async/await`, we wrap code in a `try...catch` block so failures are caught safely.
For older callback functions, Node follows an error-first pattern where the first parameter is always `err`.
In Express apps, we forward caught errors using `next(err)` so one central error handler returns a clean response.

**Hindi Recall:** Node.js mein normal aur `async/await` code ke liye `try...catch` use karte hain, aur callbacks mein pehla argument `err` check karte hain.
Express mein error ko `next(err)` se central error handler ko bhejte hain taaki server crash na ho aur clean response mile.

### 8. [Q8. What is the require() function in Node.js?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q08%20-%20What%20is%20the%20require()%20function.md)
`require()` is Node.js's built-in function for importing code from other files, built-in modules, or `npm` packages.
When you call `require()`, Node finds the file, runs its code once, saves the result in memory (caches it), and returns whatever the file exported via `module.exports`.
Because Node caches it, requiring the same file in multiple places returns the saved copy right away without running the file again.

**Hindi Recall:** `require()` CommonJS ka function hai jo doosri files, built-in modules (`fs`, `http`) ya `npm` packages ko load karta hai.
Ye file ko run karke uska `module.exports` return karta hai aur memory mein cache kar leta hai taaki dobara call karne par code phir se na chale.

### 9. [Q9. How do you create a server using Node.js?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q09%20-%20How%20do%20you%20create%20a%20server%20using%20Node.js.md)
You can create a web server directly using Node.js's built-in `http` module without installing any third-party package.
You call `http.createServer()` with a callback function that gets the incoming request (`req`) and sends back the response (`res`).
Then you call `server.listen(3000)` to start accepting traffic on port 3000.
In real-world projects, we usually put Express on top of this because it makes routing and middleware much easier.

**Hindi Recall:** Pure Node.js mein server banane ke liye built-in `http` module use karte hain.
`http.createServer((req, res) => ...)` se request handle karte hain, `res.end()` se reply bhejte hain, aur `server.listen(3000)` se server start karte hain.

### 10. [Q10. What is the Node.js REPL?](../Backend/Node/Answers/01%20-%20Node.js%20Fundamentals/Q10%20-%20What%20is%20the%20Node.js%20REPL.md)
REPL stands for Read, Eval, Print, and Loop—it is an interactive command-line shell built into Node.js.
When you type `node` in your terminal without a filename, the REPL opens and lets you type JavaScript line by line to see instant results.
It reads your input, evaluates (runs) it, prints the output, and loops back to wait for your next line.

**Hindi Recall:** REPL ka matlab Read–Eval–Print–Loop hai—ye Node.js ka interactive terminal shell hai.
Terminal mein sirf `node` likhne par ye khulta hai jahan aap bina file banaye turant chhote JS code test kar sakte hain, aur `.exit` se bahar nikal sakte hain.

## 02 - Express.js Fundamentals

### 11. [Q11. What is Express.js?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q11%20-%20What%20is%20Express.js.md)
Express.js is a lightweight and popular web framework built on top of Node.js.
While Node's built-in `http` module works, writing routes and reading request data with it takes a lot of repetitive code.
Express makes backend development much cleaner by giving us easy routing, middleware support, and simple helper methods for sending responses.

**Hindi Recall:** Express.js Node.js ke upar bana ek lightweight aur popular web framework hai.
Ye humein easy routing, middleware aur `res.json()` jaise response helpers deta hai, jisse backend aur REST API banana bahut fast aur clean ho jata hai.

### 12. [Q12. Why do we use Express.js?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q12%20-%20Why%20do%20we%20use%20Express.js.md)
We use Express.js because building a web server with plain Node.js requires too much manual boilerplate code.
In raw Node, you have to write manual `if/else` blocks for every URL, parse JSON bodies by hand, and set response headers yourself.
Express handles all of that out of the box and lets us plug in ready-made packages for authentication, CORS, and logging.

**Hindi Recall:** Hum Express.js isliye use karte hain kyunki pure Node mein har URL aur JSON body ko manually handle karna padta hai.
Express ye saara boilerplate hata deta hai aur routing, middleware, aur ready-made plugins ke saath API development bahut tez bana deta hai.

### 13. [Q13. What is middleware in Express.js?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q13%20-%20What%20is%20middleware%20in%20Express.js.md)
Middleware is simply a function that runs in the middle—after a request reaches your server and before the final response is sent back.
It receives three parameters: `req` (the incoming request), `res` (the outgoing response), and `next` (a function to move to the next step).
We use middleware for shared tasks like checking if a user is logged in, parsing JSON data, or logging requests.

**Hindi Recall:** Middleware ek function hai jo request aane aur response bhejne ke beech mein chalta hai (`req, res, next`).
Iska use logging, JSON parse karne ya authentication check karne ke liye hota hai, aur isme `next()` call karna zaroori hai warna request atak jati hai.

### 14. [Q14. What is the next() function in Express.js?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q14%20-%20What%20is%20the%20next()%20function%20in%20Express.js.md)
In Express, `next()` is a function inside middleware that tells Express, "I am finished here, move on to the next middleware or route handler."
If a middleware does not send a response back and forgets to call `next()`, the user's request hangs and eventually times out.
You can also pass an error into it like `next(err)` to jump straight to your error-handling middleware.

**Hindi Recall:** `next()` Express ko batata hai ki current middleware ka kaam ho gaya, ab agle middleware ya route par jao.
Error aane par `next(err)` seedha error handler par le jata hai, aur response bhejne ke baad `next()` kabhi call nahi karna chahiye.

### 15. [Q15. What is routing in Express.js?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q15%20-%20What%20is%20routing%20in%20Express.js.md)
Routing is how your Express app decides which function should run when a user hits a specific URL with a specific HTTP method.
For example, a `GET` request to `/users` runs a function that returns users, while a `POST` request to `/users` creates a new user.
In bigger projects, we organize routes into separate files using `express.Router()` so the main file stays clean.

**Hindi Recall:** Routing ka matlab hai har HTTP method aur URL path ko ek handler function se jodna (jaise `GET /users` par list bhejna).
Dynamic values ke liye `/users/:id` use karte hain, aur bade projects mein `express.Router()` se routes ko alag files mein rakhte hain.

### 16. [Q16. What is the difference between require() and import?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q16%20-%20Difference%20between%20require()%20and%20import.md)
Both `require()` and `import` bring code from other files or packages into your file, but they belong to two different module systems.
`require()` is from CommonJS, Node's older style that loads files synchronously wherever you call it in your code.
`import` is from ES Modules (the modern JavaScript standard), which is placed at the top of the file and works across both browsers and Node.js.

**Hindi Recall:** `require()` CommonJS ka purana tareeka hai jo synchronously aur code ke andar kahin bhi call ho sakta hai.
`import` modern ES Modules ka standard hai jo file ke top par likha jata hai, aur `"type": "module"` ya `.mjs` se Node mein chalta hai.

### 17. [Q17. What is the difference between require() and request?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q17%20-%20Difference%20between%20require()%20and%20request.md)
These two sound a bit alike, but they are completely different things with no connection to each other.
`require()` is a Node.js function used inside your code to import modules or `npm` packages like Express.
`request` refers to an HTTP network call—in Express, `req` is the incoming request object from the user, whereas for making outgoing API calls today we use built-in `fetch` or `axios` (the old `request` npm package is deprecated).

**Hindi Recall:** `require()` aur `request` bilkul alag cheezein hain—`require()` code ya `npm` packages import karne ka function hai.
Express mein `req` incoming HTTP request object hota hai jisme user ka data aata hai, aur bahar ki API call karne ke liye `fetch` ya `axios` use hota hai (purana `request` package deprecated hai).

### 18. [Q18. What is the difference between req.params and req.query?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q18%20-%20Difference%20between%20req.params%20and%20req.query.md)
Both `req.params` and `req.query` let you read values sent in the URL, just from different parts of it.
`req.params` reads dynamic values inside the URL path itself, like getting `42` from `/users/42` when your route is `/users/:id`.
`req.query` reads the optional `key=value` pairs after the question mark `?`, like `role=admin` in `/users/42?role=admin`.

**Hindi Recall:** `req.params` URL path ke andar wale dynamic part (`/users/:id` se `42`) ko padhta hai, jo kisi specific item ko identify karta hai.
`req.query` `?` ke baad wale key-value pairs (`?role=admin`) ko padhta hai, jo filtering, search aur pagination ke liye use hota hai.

### 19. [Q19. What is the difference between res.send() and res.json()?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q19%20-%20Difference%20between%20res.send()%20and%20res.json().md)
Both `res.send()` and `res.json()` send a response back to the client and end the request, but they are meant for slightly different cases.
`res.send()` is a general method that can send plain text, HTML, a Buffer, or an object, and it guesses the `Content-Type` header automatically.
`res.json()` is built specifically for APIs—it converts any value (even `null` or strings) to JSON and always sets the header to `application/json`.

**Hindi Recall:** `res.send()` text, HTML, Buffer ya object kuch bhi bhej sakta hai aur content-type khud guess karta hai.
`res.json()` khas JSON ke liye hai—ye value ko JSON mein convert karke `application/json` header set karta hai, isliye REST APIs mein `res.json()` hi best hai.

### 20. [Q20. What is app.use()?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q20%20-%20What%20is%20app.use().md)
`app.use()` is the Express method used to attach middleware or route groups to your application.
Unlike `app.get()`, which only runs for `GET` requests on an exact path, `app.use()` runs for every HTTP method and matches any URL starting with that prefix.
If you call `app.use()` without a path, it runs on every single request that reaches your server.

**Hindi Recall:** `app.use()` app mein middleware ya router group lagane ke kaam aata hai.
Ye har HTTP method par chalta hai aur path ko prefix ki tarah match karta hai—jaise `app.use('/api', ...)` `/api` se shuru hone wale saare routes par chalega.

### 21. [Q21. What is express.static()?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q21%20-%20What%20is%20express.static().md)
`express.static()` is a built-in Express middleware that serves static files—like images, CSS, client-side JavaScript, or PDFs—directly from a folder.
Instead of writing a separate route for every single image or stylesheet, you just pass your folder name (like `'public'`) to `express.static()`.
Every file inside that folder then becomes directly available in the browser by its path.

**Hindi Recall:** `express.static()` Express ka built-in middleware hai jo ek folder (jaise `public`) se images, CSS aur JS files ko seedhe serve kar deta hai.
Isse har file ke liye alag route nahi likhna padta, bas dhyan rakhein ki sirf dedicated folder serve karein, poora project root nahi.

### 22. [Q22. What are HTTP methods?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q22%20-%20What%20are%20HTTP%20methods.md)
HTTP methods—also called HTTP verbs—tell the server what kind of action the client wants to perform on a resource.
The five main methods you use every day in REST APIs map cleanly to CRUD operations: `GET` to read data, `POST` to create new data, `PUT` to replace an entire record, `PATCH` to update part of a record, and `DELETE` to remove it.
Following these standard methods makes APIs predictable and easy for any client to use.

**Hindi Recall:** HTTP methods server ko batate hain ki client data ke saath kya action karna chahta hai.
Main 5 methods hain: `GET` (read), `POST` (create), `PUT` (poora replace), `PATCH` (thoda update), aur `DELETE` (remove).

### 23. [Q23. How do you handle HTTP methods in Express.js?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q23%20-%20How%20do%20you%20handle%20HTTP%20methods%20in%20Express.js.md)
Express handles HTTP methods by giving you a matching function directly on the `app` or `router` object.
You simply call `app.get()`, `app.post()`, `app.put()`, `app.patch()`, or `app.delete()` with the URL path and a handler function.
If the same URL needs several methods, you can chain them together using `app.route()`, or use `app.all()` to handle every method on that path.

**Hindi Recall:** Express mein har HTTP verb ke liye seedha method milta hai: `app.get()`, `app.post()`, `app.put()`, `app.patch()`, aur `app.delete()`.
Ek hi URL par multiple methods handle karne ke liye `app.route(path)` se chain kar sakte hain, aur sabhi methods ke liye `app.all()` use hota hai.

### 24. [Q24. What is the app.listen() function?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q24%20-%20What%20is%20the%20app.listen()%20function.md)
`app.listen()` is the function that starts your Express web server and makes it listen for incoming requests on a specific port like `3000`.
Behind the scenes, it creates a Node.js `http` server with your Express app attached and binds it to that port.
You can also pass a callback function that runs once the server is ready, usually to log that the server is running.

**Hindi Recall:** `app.listen()` Express server ko ek port (jaise 3000) par start karta hai taaki wo user requests sun sake.
Andar se ye Node ka `http.createServer(app).listen()` hi chalata hai aur ek server object return karta hai jise graceful shutdown ke liye use kar sakte hain.

### 25. [Q24A. What are Template Engines in Express.js (EJS, Pug, Handlebars)?](../Backend/Node/Answers/02%20-%20Express.js%20Fundamentals/Q24A%20-%20What%20are%20Template%20Engines%20in%20Express.js%20(EJS%2C%20Pug%2C%20Handlebars).md)
A **Template Engine** lets Express.js generate **dynamic HTML pages on the server (SSR)** by combining static HTML templates with runtime data (like a user's name, order list, or invoice). You configure it with `app.set("view engine", "ejs")` and send rendered HTML using `res.render("profile", { user })`. Popular engines are **EJS** (looks like standard HTML with `<%= %>`), **Handlebars** (`{{ }}`, logic-less), and **Pug** (indentation-based, concise). While modern SPAs use React/Next.js + JSON APIs, template engines are still widely used for **transactional emails, PDF invoices, admin panels, and SEO pages**.

**Hindi Recall:** Template Engine Express server par hi HTML ke andar dynamic data bhar ke **Server-Side Rendered (SSR)** page banata hai (`app.set("view engine", "ejs")` + `res.render()`). Aajkal React/Next.js ke alawa **Email templates aur PDF invoices** ke liye EJS/Handlebars bahut use hote hain.

## 03 - REST API & HTTP

### 26. [Q25. What is a REST API?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q25%20-%20What%20is%20a%20REST%20API.md)
A REST API is a standard way for a frontend and backend to talk over HTTP using clean URLs and HTTP methods. Each URL points to a resource like users or orders, and the method says what to do—GET to read, POST to create, PUT or PATCH to update, and DELETE to remove. It is stateless, which means the server does not remember past requests, so every request sends everything needed, like your login token.

**Hindi Recall:** REST API frontend aur backend ke beech HTTP par baat karne ka ek simple tareeka hai.
Har URL ek resource hota hai (jaise `/users`) aur HTTP method action batata hai (GET, POST, PUT/PATCH, DELETE).
Har request stateless hoti hai, matlab server purani request yaad nahi rakhta aur har baar token saath aata hai.

### 27. [Q26. What is the difference between PUT and PATCH?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q26%20-%20Difference%20between%20PUT%20and%20PATCH.md)
Both PUT and PATCH update existing data, and the difference is how much they change. PUT replaces the whole record with what you send, so any missing fields can get erased or reset. PATCH only updates the specific fields you send and leaves everything else unchanged. So to change just a user's name, use PATCH; to replace the whole user profile, use PUT.

**Hindi Recall:** PUT poora record replace karta hai — agar koi field nahi bheji to wo hat ya reset ho sakti hai.
PATCH sirf wahi fields update karta hai jo aap bhejte ho, baaki data safe rehta hai.
Full form update ke liye PUT aur chhote single-field update ke liye PATCH use karte hain.

### 28. [Q27. What are HTTP status codes?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q27%20-%20What%20are%20HTTP%20status%20codes.md)
HTTP status codes are three-digit numbers that a server sends back to tell the client what happened with a request. They are grouped by their first digit: 2xx means success, 3xx means redirect, 4xx means the client made a mistake, and 5xx means something broke on the server. Using proper status codes helps the frontend, mobile apps, and monitoring tools react immediately without guessing.

**Hindi Recall:** HTTP status codes 3-digit numbers hote hain jo batate hain request pass hui ya fail.
2xx matlab success, 3xx redirect, 4xx client ki galti (401 login nahi, 403 permission nahi), aur 5xx server ki galti.
Sahi status code bhejne se frontend aur monitoring tools turant samajh jaate hain ki kya hua.

### 29. [Q28. How do you handle HTTP status codes in Express.js?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q28%20-%20How%20do%20you%20handle%20HTTP%20status%20codes%20in%20Express.js.md)
In Express, we set a status code using `res.status(code)` before sending the response, like `res.status(201).json(user)` when creating a user. For errors, we pass the error to `next(err)` so it goes to one central error handler placed at the bottom of the app. That central error handler reads the status code from the error—or defaults to `500` for unexpected bugs—and sends a clean JSON error back.

**Hindi Recall:** Express mein `res.status(code).json(...)` se status code bhejte hain, jaise create par 201 aur not found par 404.
Errors ke liye `next(err)` call karte hain aur sabse last mein ek 4-argument error middleware lagate hain jo status code set karta hai.
Error aane par kabhi `200` status mat bhejo, hamesha sahi 4xx ya 5xx code use karo.

### 30. [Q29. How do you handle a large number of requests in Node.js?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q29%20-%20How%20do%20you%20handle%20a%20large%20number%20of%20requests%20in%20Node.js.md)
Node.js handles many requests naturally because its event loop doesn't wait idly while databases or APIs respond. For really heavy traffic, we first avoid blocking the event loop with synchronous code or heavy calculations. Then we run multiple Node processes across all CPU cores using PM2 or clustering behind a load balancer. We also cache hot data in Redis, optimize database queries, and move slow work like emails into background queues.

**Hindi Recall:** Node ki non-blocking event loop ek saath bahut requests handle kar leti hai, bas event loop ko sync code se block mat karo.
Heavy traffic ke liye PM2 cluster se saare CPU cores use karo, load balancer lagao aur Redis caching karo.
DB mein indexes aur connection pooling rakho, aur email/PDF jaise slow kaam background queue mein daal do.

### 31. [Q30. What is WebSocket?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q30%20-%20What%20is%20WebSocket.md)
WebSocket is a protocol that keeps one open, two-way connection between the client and the server. In normal HTTP, the client always has to ask first before the server can reply. With WebSocket, after one quick starting handshake, both sides can send messages to each other anytime in real time. That makes it ideal for chat apps, live notifications, and real-time dashboards.

**Hindi Recall:** WebSocket ek persistent two-way connection hota hai jisme client aur server bina baar-baar request bheje kabhi bhi baat kar sakte hain.
Shuru mein ek chhota HTTP handshake hota hai (`101 Switching Protocols`), phir wahi connection khula rehta hai.
Chat apps, live notifications aur real-time dashboards mein Node ke saath `ws` ya `Socket.IO` use hota hai.

### 32. [Q31. Why do we use WebSocket?](../Backend/Node/Answers/03%20-%20REST%20API%20%26%20HTTP/Q31%20-%20Why%20do%20we%20use%20WebSocket.md)
We use WebSocket when we need instant, real-time updates where normal HTTP becomes slow or wasteful. With regular HTTP, the server cannot send updates on its own, so the frontend has to keep asking every few seconds—which is called polling and wastes bandwidth. WebSocket solves this by keeping one open connection so messages arrive instantly in both directions. It is great for chat, live scores, notifications, and live collaboration.

**Hindi Recall:** Normal HTTP mein server khud data nahi bhej sakta, isliye baar-baar polling karni padti hai jo slow aur wasteful hoti hai.
WebSocket ek hi open connection par turant two-way updates deta hai aur bandwidth bachata hai.
Chat, live scores aur multiplayer games ke liye best hai; simple CRUD ke liye normal REST API hi kaafi hai.

## 04 - Authentication & Security

### 33. [Q32. How does authentication work in Express.js?](../Backend/Node/Answers/04%20-%20Authentication%20%26%20Security/Q32%20-%20How%20does%20authentication%20work%20in%20Express.js.md)
Authentication in Express has three simple steps: verify login, give the user a pass, and check it on every request. When a user logs in, we check their password against the hashed (scrambled) password saved in the database using `bcrypt`. If it matches, the server creates a JWT token or a session cookie and sends it back. After that, an Express middleware verifies that token or cookie before any protected route runs.

**Hindi Recall:** Express mein login par password ko `bcrypt` se verify karke user ko session cookie ya JWT token diya jaata hai.
Uske baad har protected API request par ek auth middleware token check karke `req.user` set karta hai.
Token missing ya galat ho to middleware request ko `401 Unauthorized` ke saath wahin rok deta hai.

### 34. [Q33. What is JWT?](../Backend/Node/Answers/04%20-%20Authentication%20%26%20Security/Q33%20-%20What%20is%20JWT.md)
JWT stands for JSON Web Token, which is a digitally signed token used to prove a user's identity. It works like a tamper-proof ID card holding small data like user ID and role, signed with the server's secret key. Anyone can decode and read the data inside because it is signed, not encrypted—so never put secrets or passwords in it. If anyone changes the token, the signature check fails immediately.

**Hindi Recall:** JWT ek digitally signed token hai jiske 3 parts hote hain: `header.payload.signature`.
Ye encrypted nahi hota sirf signed hota hai, matlab data sab padh sakte hain par koi badal nahi sakta.
Server ko isse DB mein store karne ki zarurat nahi padti, par password jaise secrets payload mein kabhi mat daalo.

### 35. [Q34. How does JWT work?](../Backend/Node/Answers/04%20-%20Authentication%20%26%20Security/Q34%20-%20How%20does%20JWT%20work.md)
When a user logs in, the server creates a JWT with their user ID, role, and expiry time, and signs it with a secret key. The client stores this token—ideally in an `httpOnly` cookie that browser JavaScript cannot read—and sends it with every API request. On the backend, middleware checks the signature and expiry using the same secret key. If valid, the server immediately knows who the user is without querying the database.

**Hindi Recall:** Login par server user details aur expiry daal kar secret key se JWT sign karke client ko bhejta hai.
Client har request mein cookie ya `Authorization: Bearer` header se token wapas bhejta hai.
Server `jwt.verify()` se signature aur expiry check karta hai — sahi hone par bina DB check kiye user ko allow kar deta hai.

### 36. [Q35. What is the difference between Authentication and Authorization?](../Backend/Node/Answers/04%20-%20Authentication%20%26%20Security/Q35%20-%20Difference%20between%20Authentication%20and%20Authorization.md)
Authentication checks who you are, while authorization checks what you are allowed to do. Think of an office building: showing your ID at the gate is authentication, and which rooms your keycard opens is authorization. Authentication happens first via login or a token, and failing it returns `401 Unauthorized`. Authorization runs afterward by checking roles or ownership, and failing it returns `403 Forbidden`.

**Hindi Recall:** Authentication batata hai "aap kaun ho" (login/token check), aur Authorization batata hai "aap kya kar sakte ho" (role/permission).
Auth fail hone par `401 Unauthorized` aur permission fail hone par `403 Forbidden` bhejte hain.
Express mein pehle `auth` middleware chalta hai, phir `authorize('admin')` jaisa permission middleware.

### 37. [Q36. How do you secure a Node.js application?](../Backend/Node/Answers/04%20-%20Authentication%20%26%20Security/Q36%20-%20How%20do%20you%20secure%20a%20Node.js%20application.md)
Securing a Node.js app means adding safety checks at every layer instead of relying on one tool. I keep secrets in environment variables, enforce HTTPS, add `helmet` for safe HTTP headers, and restrict CORS so only trusted websites can call our API. I also validate all user input, hash passwords with `bcrypt`, limit request sizes, and add rate limiting. Finally, I hide stack traces in production and run `npm audit` to catch vulnerable packages.

**Hindi Recall:** Node app secure karne ke liye layers mein kaam karo: HTTPS, `helmet`, strict CORS, aur `.env` secrets safe rakho.
User input ko Zod ya `express-validator` se validate karo, passwords `bcrypt` se hash karo, aur rate limiting + body size limit lagao.
Production mein error stack trace hide rakho aur `npm audit` se packages update rakho.

### 38. [Q37. How do you secure a REST API?](../Backend/Node/Answers/04%20-%20Authentication%20%26%20Security/Q37%20-%20How%20do%20you%20secure%20a%20REST%20API.md)
To secure a REST API, we treat every incoming request as untrusted until it is checked. We enforce HTTPS, verify identity using JWT or OAuth, and check both roles and ownership so users can only view or edit their own data. We validate every input to block database attacks, apply rate limiting to stop spam requests, and cap payload sizes. Finally, we strip sensitive fields like passwords from responses and hide internal errors.

**Hindi Recall:** REST API mein har request ko untrusted maano: HTTPS, JWT auth, aur role ke saath resource ownership zaroor check karo.
Input validation (Zod/`express-validator`) se injection roko, rate limiting lagao, aur response mein password jaise fields kabhi mat bhejo.
Tokens URL mein mat bhejo aur production mein generic error messages return karo.

## 05 - Performance & Optimization

### 39. [Q38. How do you optimize performance in Node.js?](../Backend/Node/Answers/05%20-%20Performance%20%26%20Optimization/Q38%20-%20How%20do%20you%20optimize%20performance%20in%20Node.js.md)
To optimize Node.js, I first measure where the slowdown actually is instead of guessing. The most important rule is never blocking the event loop, so I avoid synchronous functions and move heavy CPU work to Worker Threads or queues. Then I use all CPU cores via PM2 clustering, cache frequent data in Redis, and add database indexes. I also enable response compression and run independent tasks in parallel using `Promise.all`.

**Hindi Recall:** Node fast rakhne ke liye pehle profiling se slow hissa dhundo aur event loop ko kabhi sync code se block mat karo.
PM2 cluster se saare CPU cores use karo, Redis caching aur DB indexes lagao, aur compression + pagination use karo.
Independent async calls ko ek-ek karke nahi, `Promise.all()` se parallel chalao.

### 40. [Q39. How do you improve API performance?](../Backend/Node/Answers/05%20-%20Performance%20%26%20Optimization/Q39%20-%20How%20do%20you%20improve%20API%20performance.md)
To speed up an API, I focus on doing less database work and sending smaller responses. First, I add database indexes, select only needed fields, and fix N+1 queries—where code accidentally runs a separate query inside a loop. Next, I cache repeated reads in Redis, run independent calls in parallel with `Promise.all`, and paginate large lists. Finally, I enable response compression and move slow jobs like sending emails to a background queue.

**Hindi Recall:** API fast karne ke liye DB par load kam karo: indexes lagao, sirf zaruri fields `.select()` karo aur loop mein queries (N+1) mat chalao.
Bar-bar mangi jaane wali data ko Redis mein cache karo, pagination + compression lagao aur `Promise.all` use karo.
Email ya PDF jaise heavy kaam background queue mein bhej kar API se turant response de do.

### 41. [Q40. How do you handle a large number of concurrent requests?](../Backend/Node/Answers/05%20-%20Performance%20%26%20Optimization/Q40%20-%20How%20do%20you%20handle%20a%20large%20number%20of%20concurrent%20requests.md)
Node.js handles high concurrency well because its event loop keeps serving other users while waiting on database or network calls. At massive scale, we run multiple stateless Node copies across all CPU cores behind a load balancer. We protect the database by reusing connections with pooling, caching hot data in Redis, and moving heavy jobs into background queues. We also stream large files and add rate limiting so traffic spikes never overload the server.

**Hindi Recall:** Node ki event loop concurrency free mein deti hai, par bade scale par stateless servers ko PM2 cluster aur load balancer ke peeche chalana padta hai.
Database bachane ke liye connection pooling aur Redis caching use karo, aur heavy kaam queues ya streams se handle karo.
Traffic spike se bachne ke liye rate limiting aur payload limits zaroor lagao.

## 06 - MongoDB & Database

### 42. [Q41. How do you connect Node.js with MongoDB?](../Backend/Node/Answers/06%20-%20MongoDB%20%26%20Database/Q41%20-%20How%20do%20you%20connect%20Node.js%20with%20MongoDB.md)
We normally use the Mongoose library to connect Node.js with MongoDB. We store our database link safely in a `.env` file and pass `process.env.MONGO_URI` into `mongoose.connect()`. We write this inside an `async` function with a `try/catch` block so we can catch any connection error early. Once connected at startup, Mongoose manages and reuses that connection across the whole app.

**Hindi Recall:** Node.js ko MongoDB se connect karne ke liye hum `mongoose.connect(process.env.MONGO_URI)` use karte hain aur error pakadne ke liye ise `try/catch` mein likhte hain.
Connection string hamesha `.env` mein rakhte hain aur server start hote hi ek baar connect karte hain.

### 43. [Q42. What are Models in Node.js?](../Backend/Node/Answers/06%20-%20MongoDB%20%26%20Database/Q42%20-%20What%20are%20Models%20in%20Node.js.md)
In Node.js with MongoDB, a Model is a class created from a Mongoose Schema that represents a database collection. While a Schema only defines the shape and rules of your data, the Model gives you ready-made methods to create, read, update, and delete records. For example, if you create a `User` model, Mongoose maps it to the `users` collection and lets you run commands like `User.find()` or `User.create()`.

**Hindi Recall:** Model ek class hoti hai jo Mongoose Schema se banti hai aur database ke ek collection ko represent karti hai.
Schema sirf data ka structure batata hai, jabki Model humein `create()`, `find()`, aur `delete()` jaise CRUD methods deta hai.
Jaise `User` model automatically MongoDB ke `users` collection se jud jaata hai.

### 44. [Q43. What are the different types of Models?](../Backend/Node/Answers/06%20-%20MongoDB%20%26%20Database/Q43%20-%20What%20are%20the%20different%20types%20of%20Models.md)
In interviews, "types of models" usually means how we structure data in Mongoose, or database models in general. In Mongoose, the two main patterns are **Embedded models**, where child data lives inside the parent document, and **Referenced models**, where one document stores the `ObjectId` of another. Mongoose also has **Discriminator models** for sharing one collection across related types. On the database side, common models are Relational (tables), Document (JSON), Key-Value, and Graph.

**Hindi Recall:** Mongoose mein mainly do model patterns hote hain: **Embedded** (data ek hi document ke andar) aur **Referenced** (`ObjectId` se dusre collection ko link karna).
Agar data sirf parent ka hissa hai to embed karo, aur agar shared ya bada hai to reference use karo.
Database level par Relational, Document, Key-Value, aur Graph models hote hain.

## 07 - React Integration

### 45. [Q44. How do you connect Node.js with React?](../Backend/Node/Answers/07%20-%20React%20Integration/Q44%20-%20How%20do%20you%20connect%20Node.js%20with%20React.md)
React and Node.js are two separate apps—React runs in the browser and Node runs on the server. They talk to each other over HTTP APIs using `fetch` or `axios`, sending and receiving JSON data. Because they run on different ports during development, we enable `cors` on the Express server or set up a dev proxy. React never connects to the database directly; every request goes through the Node API.

**Hindi Recall:** React frontend browser mein chalta hai aur Node backend server par—dono `fetch` ya `axios` ke through HTTP JSON API se baat karte hain.
Development mein alag-alag ports ki wajah se Express mein `cors()` lagana zaroori hota hai.
React kabhi seedha database se connect nahi hota, saara data Node API ke through aata hai.

## 08 - File Upload & Body Parsing

### 46. [Q45. What is file uploading in Node.js?](../Backend/Node/Answers/08%20-%20File%20Upload%20%26%20Body%20Parsing/Q45%20-%20What%20is%20file%20uploading%20in%20Node.js.md)
File uploading in Node.js means receiving a file sent by a client—like a profile photo or PDF—and saving it on your server or in cloud storage. Clients send files using `multipart/form-data` instead of normal JSON, so `express.json()` cannot read them. On the backend, we use middleware like **Multer** or **Busboy** to parse the file, check its size and type, and save it. We then store only the file's URL or path in the database.

**Hindi Recall:** File uploading mein client `multipart/form-data` ke through file bhejta hai, jise `express.json()` parse nahi kar sakta.
Server par Multer ya Busboy middleware file ko read aur validate (size/type) karke save karti hai.
Production mein files ko S3 ya Cloudinary par save karte hain aur database mein sirf unka URL store karte hain.

### 47. [Q46. What is Multer?](../Backend/Node/Answers/08%20-%20File%20Upload%20%26%20Body%20Parsing/Q46%20-%20What%20is%20Multer.md)
Multer is a popular Express middleware used to handle `multipart/form-data`, which is the format browsers use to upload files. It reads the incoming file data and attaches it to the request object as `req.file` for a single upload or `req.files` for multiple uploads. It also gives you built-in options to choose where files are saved—either on local disk or in memory—and to limit file size and type.

**Hindi Recall:** Multer ek Express middleware hai jo `multipart/form-data` yani file uploads ko handle karta hai.
Ye uploaded file ko parse karke `req.file` ya `req.files` mein daal deta hai aur storage, size limit, aur type filter control karne deta hai.
Local folder ke liye `diskStorage` aur cloud (S3) upload ke liye `memoryStorage` use karte hain.

### 48. [Q47. How do you use Multer in Node.js?](../Backend/Node/Answers/08%20-%20File%20Upload%20%26%20Body%20Parsing/Q47%20-%20How%20do%20you%20use%20Multer%20in%20Node.js.md)
First, you install Multer with `npm install multer` and configure a storage option—like `diskStorage` to choose the destination folder and filename. You can also add `limits` for max file size and a `fileFilter` to allow only specific file types like images or PDFs. Then you attach `upload.single('fieldName')` or `upload.array()` as middleware on your Express route. Inside the route handler, you read the file info from `req.file` or `req.files` and save its path to the database.

**Hindi Recall:** Pehle `multer` install karke `diskStorage` (ya `memoryStorage`), size `limits`, aur `fileFilter` set karte hain.
Phir route par `upload.single('fieldname')` ya `upload.array()` middleware lagate hain, jahan field name frontend se match hona chahiye.
Route handler mein `req.file` se file detail mil jaati hai aur uska path DB mein save kar lete hain.

### 49. [Q48. What is body-parser in Node.js?](../Backend/Node/Answers/08%20-%20File%20Upload%20%26%20Body%20Parsing/Q48%20-%20What%20is%20body-parser%20in%20Node.js.md)
`body-parser` is Express middleware that reads the incoming request body and converts it into a JavaScript object on `req.body`. In Node.js, request data arrives in small chunks as a stream, so without a parser you cannot directly read JSON or form data in your route. In modern Express (4.16 and above), `body-parser` is built right in as `express.json()` and `express.urlencoded()`, so you don't need to install the separate package anymore.

**Hindi Recall:** `body-parser` middleware incoming request ke raw data stream ko padh kar `req.body` object mein convert karta hai.
Modern Express mein ye `express.json()` aur `express.urlencoded()` ke roop mein built-in aata hai, alag package install nahi karna padta.
Ise routes se pehle lagate hain, aur file uploads (`multipart/form-data`) ke liye Multer use hota hai.

## 09 - Node.js Advanced

### 50. [Q49. What is Streaming in Node.js?](../Backend/Node/Answers/09%20-%20Node.js%20Advanced/Q49%20-%20What%20is%20Streaming%20in%20Node.js.md)
Streaming in Node.js means reading or writing data piece by piece in small chunks instead of loading the entire file into memory at once. For example, if a user downloads a 2 GB video, loading it all into RAM would crash the server, so we stream it bit by bit. Streams keep memory usage very low and let the user start receiving data right away. Node.js has four types of streams: Readable, Writable, Duplex, and Transform.

**Hindi Recall:** Streaming ka matlab hai data ko ek baar mein poora RAM mein load kiye bina chhote-chhote chunks mein process karna.
Isse memory bahut kam use hoti hai aur bade files ya video turant client tak pahunchne lagte hain.
Node mein 4 types hote hain—Readable, Writable, Duplex, Transform—aur `.pipe()` ya `pipeline()` se data flow hota hai.

### 51. [Q50. What is Clustering in Node.js?](../Backend/Node/Answers/09%20-%20Node.js%20Advanced/Q50%20-%20What%20is%20Clustering%20in%20Node.js.md)
Node.js runs JavaScript on a single thread, which means one Node process only uses one CPU core even if your server has 8 cores. Clustering solves this by running multiple copies of your Node app—called workers—that all share the same port. A primary process creates and manages these workers, and automatically restarts any worker that crashes. In production, tools like PM2 handle clustering for us with a single command.

**Hindi Recall:** Node.js single-threaded hai isliye ek process sirf ek CPU core use karta hai; Clustering se hum har CPU core par ek worker process chala sakte hain.
Saare workers ek hi port share karte hain aur primary process unhe manage aur crash hone par restart karta hai.
Production mein log `pm2 start app.js -i max` use karte hain, aur memory share na hone ki wajah se sessions Redis mein rakhte hain.

### 52. [Q51. What is process.env?](../Backend/Node/Answers/09%20-%20Node.js%20Advanced/Q51%20-%20What%20is%20process.env.md)
`process.env` is a built-in global object in Node.js that holds all your environment variables as key-value pairs. It lets your code read settings like the server `PORT`, database URL, or API keys from the system or a `.env` file instead of hardcoding them. Every value inside `process.env` is always stored as a string. Because `process` is global, you can read `process.env` anywhere in your app without importing anything.

**Hindi Recall:** `process.env` Node.js ka ek global object hai jisme environment variables key-value pair ke roop mein rehte hain.
Iski madad se hum `PORT`, database URI, aur secret keys bina code mein hardcode kiye padh sakte hain.
Isme saari values hamesha string hoti hain, aur missing hone par fallback ya error lagana chahiye.

### 53. [Q52. What is the .env file?](../Backend/Node/Answers/09%20-%20Node.js%20Advanced/Q52%20-%20What%20is%20the%20.env%20file.md)
A `.env` file is a simple text file in the root of your project where you store secret keys and configuration values in `KEY=value` format. Instead of putting passwords, database links, or JWT secrets directly in your JavaScript code, you put them in `.env` and load them into `process.env`. We always add `.env` to `.gitignore` so secrets never get pushed to GitHub. To help teammates know which keys are needed, we commit a `.env.example` file with empty values.

**Hindi Recall:** `.env` ek plain text file hoti hai jisme hum `KEY=value` format mein secrets aur config (jaise DB URI, API key) rakhte hain.
Isko `.gitignore` mein daalna zaroori hota hai taaki passwords GitHub par leak na hon, aur team ke liye `.env.example` share karte hain.
Local development mein `dotenv` ya `node --env-file=.env` se iski values `process.env` mein load hoti hain.

### 54. [Q53. How do you use environment variables in Node.js?](../Backend/Node/Answers/09%20-%20Node.js%20Advanced/Q53%20-%20How%20do%20you%20use%20environment%20variables%20in%20Node.js.md)
First, you create a `.env` file with your settings like `PORT` and `MONGO_URI`, and add `.env` to `.gitignore`. Then, at the very top of your main entry file, you load it using `require('dotenv').config()`—or run Node 20+ with `--env-file=.env`. After that, you access any value anywhere in your app using `process.env.KEY_NAME`. It is also good practice to check at startup that required variables exist so the app fails early if one is missing.

**Hindi Recall:** Sabse pehle `.env` file banakar `.gitignore` mein daalein, phir `server.js` ki pehli line par `require('dotenv').config()` lagayein (ya `node --env-file=.env` use karein).
Uske baad app mein kahin bhi `process.env.KEY` se value padh sakte hain aur startup par check kar sakte hain ki zaroori keys missing toh nahi hain.
Production mein `.env` upload karne ke bajaye hosting platform ki settings se env vars set karte hain.

## 10 - Node.js Advanced Concepts

### 55. [A1. What is Event Loop in Node.js?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A01%20-%20What%20is%20Event%20Loop%20in%20Node.js.md)
The Event Loop is the system in Node.js that lets one single JavaScript thread handle thousands of requests at the same time without getting stuck.
Whenever Node hits a slow task like reading a file, querying a database, or waiting for a timer, it sends that task to the background and moves on to the next line of code.
Once the background task finishes, its callback waits in a queue, and the Event Loop pushes it back onto JavaScript to run when the main thread is free.
Because of this, slow blocking JavaScript code will freeze the whole server, while async I/O stays fast.

**Hindi Recall:** Event Loop wo system hai jo single thread hone ke baad bhi Node.js ko fast aur non-blocking rakhta hai.
Slow kaam (file, DB, timer) background mein bhej diye jaate hain, aur main code khatam hote hi Event Loop unke callbacks ko ek-ek karke chalata hai.
Agar aap koi heavy synchronous loop chala doge, to poora Event Loop ruk jayega.

### 56. [A2. Explain Event Loop phases.](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A02%20-%20Explain%20Event%20Loop%20phases.md)
The Event Loop runs in a continuous cycle made up of 6 ordered phases, where each phase handles a specific type of callback.
The three main phases you deal with daily are Timers (for `setTimeout` and `setInterval`), Poll (the main phase that runs I/O callbacks like file or network responses and waits for new work), and Check (for `setImmediate`).
The other three are Pending Callbacks (for leftover system errors), Idle/Prepare (internal Node setup), and Close Callbacks (for cleanup like `socket.on('close')`).
Between every single phase, Node checks and empties all microtasks (`process.nextTick` first, then Promises) before moving forward.

**Hindi Recall:** Event Loop 6 phases mein ghoomta hai: Timers, Pending, Idle/Prepare, Poll, Check aur Close.
Poll phase sabse important hai kyunki yahin network aur file I/O ke callbacks chalte hain, aur uske turant baad Check phase mein `setImmediate` chalta hai.
Har phase ke beech mein Node pehle `process.nextTick` aur Promises (microtasks) ko poora khatam karta hai.

### 57. [A3. What is libuv?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A03%20-%20What%20is%20libuv.md)
`libuv` is a C library built into Node.js that runs the Event Loop and handles asynchronous operations behind the scenes.
Because JavaScript itself cannot talk directly to your computer's files or network cards, Node uses `libuv` to talk to Windows, macOS, or Linux in one consistent way.
For network requests like HTTP or TCP, `libuv` uses the operating system's built-in async features directly.
For tasks that don't have easy OS async support—like file reading, DNS lookups, compression, and cryptography—`libuv` runs them on a background thread pool of 4 threads by default.

**Hindi Recall:** `libuv` ek C library hai jo Node.js ke andar Event Loop aur background async kaam sambhalti hai.
Network calls ye seedha OS se karwati hai, lekin file system, crypto aur DNS jaise kaam apne 4-thread pool mein chalati hai.
Agar heavy file ya crypto tasks queue hone lagein, to `UV_THREADPOOL_SIZE` badha kar threads increase kar sakte hain.

### 58. [A4. What is the difference between Microtask Queue and Callback Queue?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A04%20-%20Difference%20between%20Microtask%20Queue%20and%20Callback%20Queue.md)
Both queues hold async callbacks waiting to run after your current synchronous code finishes, but the Microtask Queue has higher priority.
The Microtask Queue holds `process.nextTick()` and Promise callbacks (`.then`, `.catch`, `await`), and Node empties all of them completely before moving to the next step.
The Callback Queue (also called the macrotask queue) holds `setTimeout`, `setInterval`, `setImmediate`, and I/O callbacks, which wait for their Event Loop phase.
That's why a resolved Promise always runs before `setTimeout(..., 0)`.

**Hindi Recall:** Microtask Queue (`process.nextTick` aur Promises) ki priority zyada hoti hai aur ye har phase ke baad poori khaali hoti hai.
Callback Queue (`setTimeout`, `setImmediate`, I/O) mein callbacks Event Loop ke phases mein baari-baari chalte hain.
Isiliye Promise ka callback hamesha `setTimeout(fn, 0)` se pehle chalta hai.

### 59. [A5. What is process.nextTick()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A05%20-%20What%20is%20process.nextTick().md)
`process.nextTick()` lets you schedule a callback to run immediately after the current function finishes, before the Event Loop moves on to any timers, I/O, or even Promises.
It is the highest-priority async queue in Node.js, sitting right between synchronous code and the rest of the Event Loop.
Developers mostly use it when they want an event or callback to fire asynchronously right after setup—so the caller still has time to attach listeners.
However, you should avoid calling `process.nextTick()` in a loop, because Node will keep emptying it and starve I/O forever.

**Hindi Recall:** `process.nextTick()` callback ko current code ke turant baad chalata hai — Event Loop aage badhne aur Promises chalne se bhi pehle.
Ye event listeners attach hone ke baad event emit karne ya API ko consistent async rakhne ke kaam aata hai.
Isko loop mein recursively mat chalao warna server hang (starve) ho jayega.

### 60. [A6. What is setImmediate()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A06%20-%20What%20is%20setImmediate().md)
`setImmediate()` schedules a callback to run in the Check phase of the Event Loop, which happens right after the current I/O (Poll) phase finishes.
Even though the name says "immediate", it does not interrupt current synchronous code or run before `process.nextTick` and Promises.
It is especially handy when you want a function to run right after current file or network callbacks finish, or when you want to split heavy synchronous work into smaller chunks.
By yielding back to `setImmediate()` between chunks, incoming requests don't get blocked.

**Hindi Recall:** `setImmediate()` naam se immediate lagta hai, par ye Event Loop ke Check phase mein chalta hai — yaani I/O (Poll) phase ke turant baad.
I/O callback ke andar ye hamesha `setTimeout(fn, 0)` se pehle chalta hai.
Heavy sync kaam ko chhote chunks mein todne ke liye bhi ye best hai taaki baaki requests block na hon.

### 61. [A7. What is the difference between setTimeout() and setImmediate()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A07%20-%20Difference%20between%20setTimeout()%20and%20setImmediate().md)
Both schedule a callback to run later, but they belong to different phases of the Event Loop.
`setTimeout(fn, 0)` runs in the **Timers** phase after at least 1 millisecond, while `setImmediate(fn)` runs in the **Check** phase right after I/O callbacks finish.
If you call both at the top level of a script, either one can run first depending on how fast the process starts.
However, inside an I/O callback like reading a file or handling a request, `setImmediate()` is guaranteed to run first because Check comes right after Poll.

**Hindi Recall:** `setTimeout(fn, 0)` Timers phase mein chalta hai (minimum ~1ms wait), aur `setImmediate()` Check phase mein I/O ke turant baad chalta hai.
Top-level code mein dono ka order fix nahi hota, startup speed par depend karta hai.
Lekin kisi I/O callback ke andar `setImmediate()` hamesha `setTimeout(fn, 0)` se pehle chalta hai.

### 62. [A8. What are Promises?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A08%20-%20What%20are%20Promises.md)
A Promise is a JavaScript object that represents the future result of an async task, like fetching data from a database or an API.
It always sits in one of three states: **pending** (still running), **fulfilled** (finished with a value), or **rejected** (failed with an error).
Once a Promise settles into fulfilled or rejected, its result is locked and can never change again.
Promises replaced messy nested callbacks by letting you chain steps cleanly with `.then()` and handle errors in one place with `.catch()`.

**Hindi Recall:** Promise ek object hai jo kisi async kaam ke future result ko dikhata hai — ya to kaam pending hai, ya fulfilled (pass), ya rejected (fail).
Ek baar settle hone ke baad Promise ka state change nahi hota.
Ye callback hell khatam karta hai aur `.then()` se chaining aur `.catch()` se single error handling deta hai.

### 63. [A9. What is async/await?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A09%20-%20What%20is%20async-await.md)
`async/await` is a cleaner syntax built on top of Promises that lets you write asynchronous code so it reads like normal top-to-bottom code.
Putting `async` in front of a function guarantees it always returns a Promise, and putting `await` pauses only that function until the Promise finishes—without blocking the Event Loop.
If the awaited Promise fails, it throws an error that you can catch using standard `try/catch` blocks.
Just remember that `await` runs lines one after another, so for independent tasks you should still combine them with `Promise.all()`.

**Hindi Recall:** `async/await` Promises ko likhne ka aasan tareeka hai jisse async code normal synchronous code jaisa dikhta hai.
`async` function hamesha Promise return karta hai, aur `await` sirf us function ko rokta hai jab tak result na aa jaye — Event Loop block nahi hota.
Errors ke liye `try/catch` use karo, aur independent calls ko `Promise.all()` se ek saath chalao.

### 64. [A10. What is Promise.all()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A10%20-%20What%20is%20Promise.all().md)
`Promise.all()` takes an array of Promises, runs them in parallel, and waits until every single one succeeds.
It returns a single Promise with an array of all the results in the exact same order you passed them in—not the order they finished.
It follows a "fail-fast" rule: if even one Promise fails, `Promise.all()` rejects right away with that error.
Use it when your feature needs all pieces of data together, like loading a user's profile and permissions at the same time.

**Hindi Recall:** `Promise.all()` saare Promises ko ek saath parallel chalata hai aur tab resolve hota hai jab sab pass ho jayein.
Result same input order mein milta hai, lekin agar ek bhi Promise fail ho gaya to poora `Promise.all()` turant reject ho jata hai.
Tab use karo jab aage badhne ke liye saara data zaroori ho.

### 65. [A11. What is Promise.allSettled()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A11%20-%20What%20is%20Promise.allSettled().md)
`Promise.allSettled()` runs multiple Promises in parallel and waits until every single one finishes, whether it succeeds or fails.
Unlike `Promise.all()`, it never rejects—even if some or all tasks fail.
Instead, it gives you an array of result objects showing `{ status: 'fulfilled', value }` for successes and `{ status: 'rejected', reason }` for failures.
It's ideal for batch tasks like sending bulk emails or calling multiple APIs where partial success is okay and you want a report of what failed.

**Hindi Recall:** `Promise.allSettled()` saare Promises ke khatam hone ka wait karta hai — chahe pass hon ya fail — aur kabhi reject nahi hota.
Ye har task ka `{ status, value/reason }` object return karta hai taaki aap pass aur fail alag kar sakein.
Bulk emails, file uploads ya multi-API calls mein best hai jahan ek fail hone par baaki kaam rukna nahi chahiye.

### 66. [A12. What is Promise.race()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A12%20-%20What%20is%20Promise.race().md)
`Promise.race()` takes an array of Promises and finishes as soon as the very first Promise settles—whether it succeeds or fails.
Whichever Promise finishes first decides the final result, and the rest are simply ignored.
The most common real-world use is building a request timeout, where you race an API call against a timer that rejects after a few seconds.
Just remember that `Promise.race()` does not cancel the slower Promises; they keep running in the background unless you cancel them with `AbortController`.

**Hindi Recall:** `Promise.race()` mein jo Promise sabse pehle settle hota hai — chahe success ho ya fail — wahi winner hota hai aur uska result mil jata hai.
Iska sabse common use API calls par timeout lagana hai (API call vs timer).
Dhyan rakho, haarne wale Promises cancel nahi hote, background mein chalte rehte hain.

### 67. [A13. What is Promise.any()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A13%20-%20What%20is%20Promise.any().md)
`Promise.any()` takes an array of Promises and resolves as soon as the first Promise **succeeds**, completely ignoring earlier failures.
Unlike `Promise.race()`, a quick failure won't break it—it keeps waiting for a winner.
It only rejects if **every single** Promise fails, returning an `AggregateError` that holds all the individual error reasons.
This makes it great for redundant setups, like querying a primary server and a backup mirror at the same time and taking whichever healthy response arrives first.

**Hindi Recall:** `Promise.any()` sabse pehle **pass** hone wale Promise ka result deta hai — beech mein koi fail ho jaye to ignore kar deta hai.
Ye tabhi fail hota hai jab saare Promises reject ho jayein, aur tab `AggregateError` deta hai.
Primary + backup API ya multiple servers se fastest working response lene ke liye best hai.

### 68. [A14. What is callback hell and how do you avoid it?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A14%20-%20What%20is%20callback%20hell%20and%20how%20do%20you%20avoid%20it.md)
Callback hell happens when you put async callbacks inside other callbacks several levels deep, creating hard-to-read nested code often called the "pyramid of doom".
Because each step depends on the previous one, you end up repeating error checks at every level, which makes bugs hard to spot and code hard to maintain.
The cleanest way to avoid it today is using `async/await` or Promises, which turn nested steps into flat top-to-bottom code with one `try/catch` or `.catch()`.
You can also break big handlers into small named functions and run independent tasks together with `Promise.all()`.

**Hindi Recall:** Callback hell tab banta hai jab ek callback ke andar doosra aur uske andar teesra callback likhte hain — code padhna aur debug karna mushkil ho jata hai.
Isse bachne ke liye `async/await` ya Promises use karo, jisse code seedha aur clean rehta hai aur error ek `try/catch` mein handle hota hai.
Chhote named functions aur `Promise.all()` bhi code ko flat rakhte hain.

### 69. [A15. What is EventEmitter?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A15%20-%20What%20is%20EventEmitter.md)
`EventEmitter` is a built-in class in Node's `events` module that lets different parts of your app talk to each other using named events.
Instead of calling functions directly, one part emits an event like `'orderPlaced'` and any registered listeners react to it (the publish–subscribe pattern).
You attach listeners with `.on()` or `.once()`, and trigger them with `.emit()`, which runs those listeners synchronously in the order they were added.
Many core Node features—including Streams, HTTP servers, and network sockets—are built directly on top of `EventEmitter`.

**Hindi Recall:** `EventEmitter` Node ke `events` module ki class hai jo publish-subscribe pattern deti hai — `.on()` se listener lagao aur `.emit()` se event fire karo.
Listeners registration ke order mein synchronously chalte hain, aur `.once()` sirf ek baar chalta hai.
Dhyan rakho: agar `'error'` event emit hua aur koi listener nahi hai, to Node app crash ho jayega.

### 70. [A16. What is Buffer in Node.js?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A16%20-%20What%20is%20Buffer%20in%20Node.js.md)
A Buffer is a fixed-size chunk of raw binary memory (bytes) stored outside V8's normal JavaScript heap.
JavaScript strings are great for text, not raw bytes—so Node uses Buffers to work directly with binary data like files, images, TCP network packets, and encryption.
You usually create them with `Buffer.from()` or `Buffer.alloc()`, and convert them to readable formats like `utf8`, `hex`, or `base64` using `.toString()`.
One common detail to watch out for is that `buf.length` counts bytes, not text characters, and `Buffer.allocUnsafe()` can expose leftover memory until overwritten.

**Hindi Recall:** Buffer raw binary data (bytes) rakhne ka fixed-size block hai jo V8 heap ke bahar store hota hai.
JavaScript strings text ke liye hain, isliye files, images, network packets aur crypto handle karne ke liye Node Buffer use karta hai.
`buf.length` bytes batata hai characters nahi, aur `Buffer.alloc()` safe zero-filled memory deta hai.

### 71. [A17. What are Streams in Node.js and their types?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A17%20-%20What%20are%20Streams%20in%20Node.js%20and%20their%20types.md)
Streams let Node.js read or write data piece by piece in small chunks instead of loading the entire file or payload into memory at once.
This keeps RAM usage low when handling huge files and lets you start sending data to the client right away without waiting for the whole thing to load.
Streams are built on `EventEmitter` and come in four types: **Readable** (reading data), **Writable** (writing data), **Duplex** (reading and writing independently), and **Transform** (modifying data as it flows through).
They also manage **backpressure**, which automatically slows down a fast reader when a slow writer can't keep up.

**Hindi Recall:** Streams data ko ek saath memory mein load karne ke bajay chhote-chhote chunks mein read ya write karte hain, jisse RAM kam lagti hai.
Iske 4 types hain: Readable (padhna), Writable (likhna), Duplex (dono ek saath), aur Transform (beech mein data modify karna, jaise zip).
Production mein `.pipe()` se better `pipeline()` use karo kyunki ye backpressure ke saath errors aur cleanup bhi sambhalta hai.

### 72. [A18. What is the difference between readFile() and createReadStream()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A18%20-%20Difference%20between%20readFile()%20and%20createReadStream().md)
`fs.readFile()` reads an entire file into RAM first and only passes the data to your code once the whole file is loaded.
`fs.createReadStream()` reads the file piece by piece in small chunks (64 KB by default) and sends each chunk to you right away.
`readFile()` is simple and fine for small config or JSON files, while `createReadStream()` is much safer for large videos, logs, CSVs, or file downloads.
Using `readFile()` on large files under heavy traffic can quickly exhaust server memory and crash your app.

**Hindi Recall:** `readFile()` poori file ko ek baar mein RAM mein load karta hai, jabki `createReadStream()` file ko 64 KB ke chhote chunks mein padhta hai.
Chhoti JSON ya config files ke liye `readFile()` theek hai, par badi files ya video streaming ke liye `createReadStream()` use karna chahiye warna server ki memory full ho sakti hai.
Streams se client ko pehla byte bhi turant milna shuru ho jata hai.

### 73. [A19. What are Worker Threads?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A19%20-%20What%20are%20Worker%20Threads.md)
Worker Threads (from Node's `worker_threads` module) let you run heavy JavaScript code in parallel on separate threads inside the same Node process.
Because Node's main Event Loop runs on a single thread, heavy CPU work like resizing images, generating PDFs, or parsing huge files blocks all other users.
Each Worker Thread gets its own JavaScript engine and Event Loop, talks to the main thread via messages (`postMessage`), and can even share memory using `SharedArrayBuffer`.
You should use Worker Threads only for CPU-heavy work—never for normal I/O like database or API calls, which the Event Loop already handles efficiently.

**Hindi Recall:** Worker Threads ek hi Node process ke andar alag threads par JavaScript parallel chalate hain taaki heavy CPU kaam main Event Loop ko block na kare.
Har worker ka apna V8 aur Event Loop hota hai aur ye `postMessage` se data bhejta hai (aur `SharedArrayBuffer` se memory share kar sakta hai).
I/O calls ke liye iski zaroorat nahi hai — ye sirf image processing, crypto ya heavy calculation ke liye use hota hai.

### 74. [A20. What is the difference between Worker Threads and Cluster?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A20%20-%20Difference%20between%20Worker%20Threads%20and%20Cluster.md)
Cluster and Worker Threads both help you use multiple CPU cores, but they solve different problems.
**Cluster** starts multiple separate Node **processes**, each with its own memory, and shares the same network port—so it is used to scale a whole web server across CPU cores.
**Worker Threads** start multiple **threads inside a single process** that can share memory (`SharedArrayBuffer`), so they are used to offload heavy CPU work without blocking the main Event Loop.
In short, use Cluster (or PM2) to handle more HTTP traffic, and Worker Threads for heavy calculations like image resizing or parsing.

**Hindi Recall:** Cluster mein multiple alag Node processes chalte hain (har ek ki alag memory) aur sab same port par HTTP requests handle karte hain — server scale karne ke liye.
Worker Threads ek hi process ke andar threads banate hain jo memory share kar sakte hain — heavy CPU tasks ke liye.
Traffic badhane ke liye Cluster use karo, aur image/crypto jaise heavy kaam ke liye Worker Threads.

### 75. [A21. What is memory leak in Node.js?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A21%20-%20What%20is%20memory%20leak%20in%20Node.js.md)
A memory leak happens when objects your app no longer needs cannot be cleaned up by the Garbage Collector because some part of your code still holds a reference to them.
Because that unused memory never gets freed, RAM keeps climbing over time until the app slows down and crashes with an "out of memory" error.
The most common causes in Node.js are growing in-memory caches or arrays without a limit, forgotten `setInterval` timers, event listeners that are never removed, and unclosed database connections or streams.
You detect leaks by watching `process.memoryUsage()` over time and comparing heap snapshots in Chrome DevTools using `node --inspect`.

**Hindi Recall:** Memory leak tab hota hai jab bekaar objects abhi bhi code mein referenced reh jaate hain aur Garbage Collector unhe free nahi kar pata.
Common reasons: bina limit ka cache ya array, band na kiye gaye `setInterval`, remove na kiye gaye listeners, aur unclosed connections.
`process.memoryUsage()` aur Chrome DevTools ke heap snapshots se leak pakadte hain, aur LRU cache ya Redis TTL se fix karte hain.

### 76. [A22. How does Garbage Collection work?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A22%20-%20How%20does%20Garbage%20Collection%20work.md)
Node.js uses V8's automatic Garbage Collector (GC) to free memory that your app is no longer using, so you don't allocate and free memory manually.
It works on a simple rule called **reachability**: starting from roots like globals, the active call stack, and closures, V8 keeps everything it can reach and deletes everything else.
To stay fast, V8 splits the heap into **New Space** (for fresh short-lived objects, cleaned very frequently and quickly) and **Old Space** (for objects that survive multiple checks, cleaned less often).
In Old Space, V8 uses Mark-Sweep-Compact (marking live objects, sweeping dead ones, and tidying up gaps) mostly in the background so your app pauses as little as possible.

**Hindi Recall:** Node.js mein V8 engine ka Garbage Collector khud unused memory ko free karta hai.
Ye roots (globals, call stack, closures) se check karta hai ki kaun se objects abhi bhi reachable hain, aur baaki sab delete kar deta hai.
Naye short-lived objects New Space mein jaldi clean hote hain, aur lambe tikne wale objects Old Space mein Mark-Sweep-Compact se saaf hote hain.

### 77. [A23. What is the difference between spawn(), exec() and fork()?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A23%20-%20Difference%20between%20spawn()%2C%20exec()%20and%20fork().md)
All three methods come from Node's `child_process` module to run external tasks outside the main Event Loop, and the main difference is how they handle output and communication.
`spawn()` runs a command directly without a shell and **streams** output chunk by chunk, making it best for long-running jobs or large data like `ffmpeg` or `git`.
`exec()` runs a command inside a **shell** and buffers the entire output in memory (up to a 1 MB default limit), so it's only good for quick commands with tiny output—and unsafe with untrusted user input.
`fork()` is a special version of `spawn()` specifically for launching another **Node.js script** with a built-in message channel (IPC) so parent and child can send JS objects back and forth.

**Hindi Recall:** `spawn()` output ko chunks mein stream karta hai aur bina shell ke chalta hai — bade ya long processes (`ffmpeg`, `git`) ke liye safe aur best hai.
`exec()` shell ke andar chalta hai aur poora output memory mein buffer karta hai — sirf chhote commands ke liye, par user input se command injection ka risk rehta hai.
`fork()` naya Node.js child process banata hai jisme built-in IPC channel (`send`/`message`) hota hai.

### 78. [A24. What is REPL in Node.js?](../Backend/Node/Answers/10%20-%20Node.js%20Advanced%20Concepts/A24%20-%20What%20is%20REPL%20in%20Node.js.md)
REPL stands for **Read–Eval–Print–Loop**, which is Node.js's built-in interactive command-line playground.
When you run `node` in your terminal without a file name, it opens the REPL where it **reads** a line of JavaScript, **evaluates** (runs) it, **prints** the result, and **loops** back for the next line.
Developers use it to quickly test JavaScript snippets, regular expressions, or built-in modules like `crypto` and `path` without creating a separate file.
Node also provides a `repl` core module so you can even embed a custom interactive shell inside your own CLI tools.

**Hindi Recall:** REPL ka matlab hai Read-Eval-Print-Loop — terminal mein sirf `node` likhne par khulne wala interactive JavaScript shell.
Ye aapki line padhta hai, run karta hai, output print karta hai, aur agle command ka wait karta hai — quick testing ke liye bahut useful hai.
Isme `_` pichhla result rakhta hai, `.help`/`.exit`/`.save` commands milte hain, aur `repl` module se custom CLI bhi bana sakte hain.

## 11 - Express.js Advanced Concepts

### 79. [E1. What is express.Router()?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E01%20-%20What%20is%20express.Router().md)
`express.Router()` creates a mini Express app that holds its own routes and middleware.
Instead of putting every route inside one huge `app.js` file, we split routes by feature like users or products into separate files.
Then we attach each router to the main app using `app.use()`.
This keeps our code clean, modular, and easy to maintain.

**Hindi Recall:** `express.Router()` ek mini Express app jaisa hota hai jisme apne alag routes aur middleware hote hain.
Bade project mein saare routes `app.js` mein likhne ke bajaye hum feature-wise files banate hain aur `app.use()` se mount karte hain.
Isse code clean rehta hai aur middleware sirf usi router ke routes par lagta hai.

### 80. [E2. What is the difference between application-level and router-level middleware?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E02%20-%20Difference%20between%20application-level%20and%20router-level%20middleware.md)
Application-level middleware is attached to the main `app` object, so it can run for every request in the whole application.
Router-level middleware is attached to an `express.Router()` instance, so it only runs for routes inside that router.
We use application-level middleware for global tasks like JSON body parsing, logging, and CORS.
We use router-level middleware for specific feature groups, like requiring login only on admin or profile routes.

**Hindi Recall:** Application-level middleware `app` par lagta hai aur poori app ke requests par chalta hai, jaise CORS ya `express.json()`.
Router-level middleware `express.Router()` par lagta hai aur sirf usi router ke routes par chalta hai, jaise admin routes par auth.
Main farq scope ka hai — global kaam ke liye `app` aur specific routes ke liye `router` use karte hain.

### 81. [E3. What is error-handling middleware?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E03%20-%20What%20is%20error-handling%20middleware.md)
Error-handling middleware is a special Express middleware that takes four arguments: `(err, req, res, next)`.
Express identifies it by those four parameters and automatically jumps to it whenever you pass an error to `next(err)`.
It lets us catch errors and send a clean, consistent JSON response instead of crashing or exposing raw stack traces.
We always register it at the very end of the app, after all other routes and middleware.

**Hindi Recall:** Error-handling middleware ek special function hai jisme 4 arguments hote hain — `(err, req, res, next)`.
Jab bhi koi error throw hota hai ya hum `next(err)` call karte hain, Express seedha is middleware par aa jata hai.
Ise hamesha sabse last mein lagate hain aur async functions mein `try/catch` se `next(err)` bhejna zaroori hai.

### 82. [E4. How do you create custom middleware?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E04%20-%20How%20do%20you%20create%20custom%20middleware.md)
To create custom middleware, you write a function that accepts `(req, res, next)` and register it with `app.use()` or on a specific route.
Inside the function, you can run logic like logging or checking a token, and attach data to `req` for later handlers.
When the work is done, you call `next()` to pass control forward, or send a response early to stop the request.
If you forget to call `next()` or send a response, the request will hang forever.

**Hindi Recall:** Custom middleware banane ke liye bas ek function likhna hota hai jisme `(req, res, next)` parameters hote hain.
Isme hum logging, auth token check ya validation kar sakte hain aur `req` mein data add kar sakte hain.
Kaam hone par `next()` call karna zaroori hai, warna request wahin atak jayegi.

### 83. [E5. How does middleware execution order work?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E05%20-%20How%20does%20middleware%20execution%20order%20work.md)
Express runs middleware strictly from top to bottom in the exact order you register it in your code.
Each middleware runs, does its job, and calls `next()` to hand control to the next matching middleware or route.
If a middleware sends a response without calling `next()`, the chain stops right there.
That is why parsers like `express.json()` must come first, then routes, then the 404 handler, and the error handler at the very end.

**Hindi Recall:** Express mein middleware bilkul usi order mein chalta hai jis order mein aapne code mein likha hai — upar se neeche.
Har middleware `next()` call karke agle step ko control deta hai, ya response bhej kar chain rok deta hai.
Sahi order yeh hai: pehle body parser aur auth, phir routes, phir 404 handler, aur sabse last mein error handler.

### 84. [E6. How do you implement centralized error handling?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E06%20-%20How%20do%20you%20implement%20centralized%20error%20handling.md)
Centralized error handling means sending every error in the app to one single error-handling middleware instead of handling errors separately in every route.
We usually create a small `AppError` class to attach an HTTP status code and message to errors.
In async routes, we use `try/catch` or an `asyncHandler` wrapper to forward any failure to `next(err)`.
Then our single error handler at the end logs the error, hides stack traces in production, and sends a uniform JSON response.

**Hindi Recall:** Centralized error handling mein har route mein `res.status(500)` likhne ke bajaye saare errors ko `next(err)` se ek central middleware mein bhejte hain.
Iske liye ek `AppError` class, async errors ke liye `asyncHandler` wrapper, aur sabse last mein ek 4-argument error handler lagate hain.

### 85. [E7. How do you validate request data?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E07%20-%20How%20do%20you%20validate%20request%20data.md)
We validate request data using middleware that checks `req.body`, `req.params`, and `req.query` before the controller runs.
Libraries like `Zod`, `Joi`, or `express-validator` let us define clear rules like required fields, valid emails, or minimum password length.
If the input is invalid, we immediately return a `400` or `422` response with clear field errors instead of hitting the database.
We also sanitize inputs by trimming spaces or stripping harmful characters to prevent crashes and injection attacks.

**Hindi Recall:** Request data (`body`, `params`, `query`) ko controller se pehle ek middleware mein validate karna chahiye.
Iske liye `Zod`, `Joi` ya `express-validator` use karte hain aur galat data par `400` ya `422` error return karte hain.
Saath hi inputs ko sanitize (trim, escape) bhi karte hain taaki database safe rahe aur server crash na ho.

### 86. [E8. How do you implement pagination, filtering and sorting?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E08%20-%20How%20do%20you%20implement%20pagination%2C%20filtering%20and%20sorting.md)
We read parameters like `page`, `limit`, `sort`, and filter fields from `req.query`.
First, we set safe defaults and cap `limit` so nobody can request too many records at once.
Then we build a whitelisted filter object, apply `.sort()`, `.skip()`, and `.limit()` on the database query, and return the data along with total pages.
For very large or fast-changing feeds, cursor-based pagination (using the last item's ID) is faster than `skip`.

**Hindi Recall:** `req.query` se `page`, `limit`, `sort` aur filter values lekar safe defaults lagate hain (jaise max limit 100).
Phir whitelist kiye hue fields par database mein `.sort()`, `.skip()` aur `.limit()` laga kar data aur total pages return karte hain.
Bahut bade data ke liye `skip` ki jagah cursor-based pagination (`_id > lastId`) use karna fast hota hai.

### 87. [E9. How do you implement API versioning?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E09%20-%20How%20do%20you%20implement%20API%20versioning.md)
API versioning lets us update or change an API without breaking older mobile apps or frontend clients.
The simplest and most common approach in Express is URL path versioning, where we mount separate routers under `/api/v1` and `/api/v2`.
Other options include passing the version in a request header (like `Accept-Version`) or as a query parameter (`?version=2`).
We only create a new version for breaking changes like renaming or removing fields, while keeping shared business logic in services.

**Hindi Recall:** API versioning isliye karte hain taaki naye changes se purane clients ya mobile apps break na hon.
Express mein sabse popular tareeka URL versioning hai (`/api/v1`, `/api/v2`), jahan har version ka alag router mount hota hai.
Naya version sirf breaking changes par banate hain aur purane version ko hatane se pehle deprecation warning dete hain.

### 88. [E10. How do you handle large request payloads?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E10%20-%20How%20do%20you%20handle%20large%20request%20payloads.md)
The golden rule for large payloads is to never load the whole request into server memory at once.
For JSON requests, we set a strict size limit on `express.json({ limit: '1mb' })` and return a `413 Payload Too Large` error if exceeded.
For large file uploads, we stream files straight to disk or cloud storage like S3, or let the client upload directly using a presigned URL.
If the request triggers heavy work like CSV imports, we save a job in a background queue and return `202 Accepted` right away.

**Hindi Recall:** Bade payload ko kabhi ek saath server ki memory (RAM) mein load nahi karna chahiye.
JSON par `limit` lagao aur limit cross hone par `413` error do; badi files ko stream karo ya S3 presigned URL se direct upload karao.
Agar processing heavy ho (jaise bada CSV import), to kaam background queue mein daal kar turant `202 Accepted` return karo.

### 89. [E11. How do you prevent duplicate API requests or duplicate records?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E11%20-%20How%20do%20you%20prevent%20duplicate%20API%20requests%20or%20duplicate%20records.md)
Duplicate issues happen on two sides: repeated client requests (double-clicks or network retries) and race conditions in the database.
To handle duplicate requests, especially for payments or orders, the client sends a unique `Idempotency-Key` header so the server runs it once and returns the saved response on retries.
To prevent duplicate records in the database, we add a unique index (like on `email`) instead of relying on a risky "check then insert" in code.
If two requests arrive at the exact same time, the database blocks the second insert with a conflict error (`409`), or we use an atomic upsert.

**Hindi Recall:** Duplicate requests rokne ke liye client se `Idempotency-Key` header lete hain taaki retry par same action dobara na ho.
Duplicate database records rokne ke liye sirf code mein check karne ke bajaye DB par `unique` index lagate hain aur error `11000` par `409` return karte hain.
Frontend par button disable karna sirf UX hai — asli safety DB unique constraint aur idempotency key se milti hai.

### 90. [E12. How do you implement rate limiting?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E12%20-%20How%20do%20you%20implement%20rate%20limiting.md)
Rate limiting protects your API from abuse, brute-force logins, and traffic spikes by capping how many requests a user or IP can make in a time window.
In Express, we use the `express-rate-limit` middleware to set a time window and max request count, returning `429 Too Many Requests` when exceeded.
We apply stricter limits on sensitive routes like login, OTP, and password reset, and higher limits on normal API routes.
In production with multiple server instances, we connect it to a shared Redis store so all servers share the same request count.

**Hindi Recall:** Rate limiting API ko spam, DDoS aur brute-force attacks se bachane ke liye lagate hain, jaise `express-rate-limit` package se.
Limit cross hone par `429` status return karte hain, aur login/OTP routes par strict limit rakhte hain.
Production mein multiple servers hone par Redis store use karna zaroori hai taaki saare servers ka counter shared rahe.

### 91. [E13. How do you handle file upload validation?](../Backend/Node/Answers/11%20-%20Express.js%20Advanced%20Concepts/E13%20-%20How%20do%20you%20handle%20file%20upload%20validation.md)
When accepting file uploads with Multer, we never trust the filename or MIME type sent by the client.
First, we set a strict file size limit and check both the file extension and MIME type against an allowlist.
For real security, we inspect the file's magic bytes (actual file signature) to make sure a renamed script isn't pretending to be an image.
Finally, we rename the file with a safe random name and store it outside the public folder or in cloud storage like S3.

**Hindi Recall:** File upload mein client ke MIME type aur extension par kabhi bharosa nahi karte — size limit, allowlist aur magic bytes check lagate hain.
File ka naam sanitize ya random UUID rakhte hain taaki path traversal attack na ho sake.
Files ko public folder ke bahar ya S3 mein store karte hain, aur images ko `sharp` se re-encode karna best practice hai.

## 12 - Authentication and Security

### 92. [S1. What is the difference between Access Token and Refresh Token?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S01%20-%20Difference%20between%20Access%20Token%20and%20Refresh%20Token.md)
An access token is a short-lived token, usually valid for 5 to 15 minutes, that the client sends with every API request to prove the user is logged in.
A refresh token is a long-lived token, valid for days or weeks, whose only job is to get a new access token when the old one expires.
We use both so that if an access token is stolen, the damage is very small, while the user still stays logged in smoothly without typing their password again.

**Hindi Recall:** Access token chhota hota hai (5–15 min) aur har API request mein jaata hai.
Refresh token lamba hota hai (7–30 din) aur sirf naya access token lene ke kaam aata hai.
Isse user ko baar-baar login nahi karna padta aur token leak hone par risk bhi kam rehta hai.

### 93. [S2. How does Refresh Token work?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S02%20-%20How%20does%20Refresh%20Token%20work.md)
When a user logs in, the server gives them a short access token and a long refresh token, and saves the refresh token in the database.
When the access token expires, the client sends the refresh token to a `/refresh` endpoint.
The server checks the token against the database and, if it is valid, sends back a fresh access token.

**Hindi Recall:** Login par server do token deta hai — access token aur refresh token, aur refresh token DB mein save hota hai.
Jab access token expire hota hai, client `/refresh` call karke naya access token le leta hai.
Logout par server DB se refresh token hata deta hai, jisse session turant band ho jaata hai.

### 94. [S3. What is Role-Based Access Control (RBAC)?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S03%20-%20What%20is%20Role-Based%20Access%20Control%20(RBAC).md)
Role-Based Access Control, or RBAC, means giving permissions to roles instead of individual users.
For example, we create roles like `admin`, `editor`, and `user`, and assign each role what it is allowed to do.
Then each user gets a role, and Express middleware checks that role before letting them access a route.

**Hindi Recall:** RBAC mein permissions seedhe user ko nahi balki role ko di jaati hain, jaise `admin` ya `user`.
Har user ko ek role milta hai aur middleware check karta hai ki us role ko route access karne ki permission hai ya nahi.
Agar permission nahi hai, to server `403 Forbidden` bhej deta hai.

### 95. [S4. What is bcrypt?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S04%20-%20What%20is%20bcrypt.md)
`bcrypt` is a popular library used to hash passwords safely before saving them in the database.
Unlike fast algorithms like SHA-256, `bcrypt` is intentionally slow and adds a random salt automatically to every password.
Because it is one-way and slow, attackers cannot easily reverse or brute-force passwords even if the database is leaked.

**Hindi Recall:** `bcrypt` ek password hashing library hai jo password ko safe one-way hash mein badalti hai.
Ye jaan-boojh kar slow hoti hai aur har password mein random salt add karti hai.
Login par hum `bcrypt.compare()` se plain password aur DB wale hash ko match karte hain.

### 96. [S5. What is password hashing?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S05%20-%20What%20is%20password%20hashing.md)
Password hashing means turning a plain-text password into a fixed-length, unreadable string using a one-way algorithm.
Unlike encryption, hashing cannot be reversed back to the original password.
When a user logs in, we hash the password they typed and compare it with the hash saved in the database.

**Hindi Recall:** Password hashing ka matlab hai password ko ek unreadable one-way string mein badalna jise wapas decode nahi kiya ja sakta.
Ismein random salt bhi milaya jaata hai taaki same password ka hash har user ke liye alag bane.
Login ke waqt naye input ka hash DB ke hash se match kiya jaata hai.

### 97. [S6. How do you store passwords securely?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S06%20-%20How%20do%20you%20store%20passwords%20securely.md)
We never store plain-text or encrypted passwords; instead, we always hash them using a slow, salted algorithm like `bcrypt` or `argon2`.
In Node.js, we usually hash the password inside a Mongoose `pre('save')` hook before saving the user, and mark the password field so it is never returned in API responses.
We also enforce strong password rules and add rate limiting on login to block guessing attacks.

**Hindi Recall:** Passwords ko kabhi plain text ya encrypted form mein nahi, balki hamesha `bcrypt` ya `argon2` se hash karke store karna chahiye.
Mongoose ke `pre('save')` hook mein password hash karein aur API response mein password field kabhi wapas na bhejein.
Saath mein strong password policy aur login rate limiting zaroor lagayein.

### 98. [S7. What is Helmet.js in Node.js?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S07%20-%20What%20is%20Helmet.js%20in%20Node.js.md)
Helmet.js is a lightweight Express middleware that secures your app by automatically setting important HTTP security headers.
With just one line, `app.use(helmet())`, it helps protect against common attacks like XSS, clickjacking, and MIME-type sniffing.
It also removes the `X-Powered-By` header so attackers cannot easily tell your server is running Express.

**Hindi Recall:** Helmet.js ek Express middleware hai jo automatically important HTTP security headers set karta hai.
Ye XSS, clickjacking aur MIME sniffing jaise common attacks se bachata hai aur `X-Powered-By` header hata deta hai.
Bas `app.use(helmet())` ko routes se pehle lagana hota hai.

### 99. [S8. What is Rate Limiting?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S08%20-%20What%20is%20Rate%20Limiting.md)
Rate limiting controls how many requests a user or IP address can send to your API within a fixed time window.
For example, you might allow 100 requests per minute per IP, and return a `429 Too Many Requests` error if someone crosses that limit.
It protects your server from brute-force login attempts, API abuse, scraping, and basic denial-of-service floods.

**Hindi Recall:** Rate limiting ka matlab hai ek fixed time mein user ya IP kitni requests bhej sakta hai, uski limit set karna.
Agar koi limit cross karta hai, to server `429 Too Many Requests` error deta hai.
Ye brute-force attacks, API abuse aur server overload se bachata hai.

### 100. [S9. What is XSS?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S09%20-%20What%20is%20XSS.md)
XSS, or Cross-Site Scripting, happens when an attacker injects malicious JavaScript into a website so it runs in other users' browsers.
Because the browser thinks the script came from your trusted site, the attacker can steal session data, redirect users, or act on their behalf.
We prevent XSS mainly by escaping output before rendering it, avoiding dangerous DOM properties like `innerHTML`, and using a Content Security Policy.

**Hindi Recall:** XSS mein attacker aapki website par malicious JavaScript inject kar deta hai jo doosre users ke browser mein run hoti hai.
Isse bachne ka sabse main tareeka hai user input ko escape karna aur `innerHTML` ki jagah `textContent` use karna.
Saath mein `HttpOnly` cookies aur Helmet ka `Content-Security-Policy` header extra safety deta hai.

### 101. [S10. What is CSRF?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S10%20-%20What%20is%20CSRF.md)
CSRF, or Cross-Site Request Forgery, tricks a logged-in user's browser into sending an unwanted request to your site from another malicious website.
Because browsers automatically attach cookies to requests for your domain, your server thinks the logged-in user actually meant to do that action.
We prevent it by setting `SameSite=Strict` or `Lax` on cookies and using anti-CSRF tokens on state-changing requests.

**Hindi Recall:** CSRF mein ek malicious site logged-in user ke browser se aapke server par unwanted request bhejwa deti hai.
Kyunki browser cookies automatically attach kar deta hai, server ko lagta hai request asli user ne bheji hai.
Isse bachne ke liye cookie mein `sameSite: 'strict'` lagate hain aur forms mein CSRF token use karte hain.

### 102. [S11. What is SQL Injection and NoSQL Injection?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S11%20-%20What%20is%20SQL%20Injection%20and%20NoSQL%20Injection.md)
Injection happens when untrusted user input is treated as part of a database query instead of plain data.
In SQL injection, attackers send special SQL strings like `' OR '1'='1` to bypass login or steal rows when queries are built by string concatenation.
In NoSQL injection, like in MongoDB, attackers send query objects like `{ "$ne": null }` to trick operators; we prevent both by using parameterized queries and strict input validation.

**Hindi Recall:** Injection tab hota hai jab user ka input database query ka hissa ban jaata hai.
SQL injection mein string jodkar query banane se attack hota hai, jabki NoSQL (MongoDB) mein `$ne` ya `$gt` jaise objects bhejkar bypass kiya jaata hai.
Bachne ke liye SQL mein parameterized queries aur MongoDB mein input type validation ya `sanitizeFilter` use karein.

### 103. [S12. What is HTTP-only Cookie?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S12%20-%20What%20is%20HTTP-only%20Cookie.md)
An `HttpOnly` cookie is a cookie that JavaScript in the browser cannot read or modify through `document.cookie`.
The browser still sends it automatically to the server with matching HTTP requests.
This makes it much safer for storing session IDs or refresh tokens, because even if an XSS attack runs JavaScript on your page, it cannot steal the cookie.

**Hindi Recall:** `HttpOnly` cookie ek aisi cookie hoti hai jise browser ka JavaScript (`document.cookie`) read nahi kar sakta.
Browser har HTTP request ke saath ise server ko automatically bhej deta hai.
Isliye XSS attack hone par bhi hacker aapka token chura nahi paata.

### 104. [S13. Where should JWT be stored?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S13%20-%20Where%20should%20JWT%20be%20stored.md)
The safest standard way is to store the short-lived access token in JavaScript memory, and the long-lived refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie.
We avoid `localStorage` because any XSS script on the page can read `localStorage` and steal the token.
Putting the refresh token in an `HttpOnly` cookie protects it from JavaScript, while keeping the access token in memory limits exposure.

**Hindi Recall:** JWT ko `localStorage` mein store nahi karna chahiye kyunki XSS attack se koi bhi script use padh sakti hai.
Best tareeka hai ki short-lived access token ko app ki memory mein rakhein aur refresh token ko `HttpOnly` cookie mein.
Isse XSS aur CSRF dono se behtar safety milti hai.

### 105. [S14. How do you prevent brute-force attacks?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S14%20-%20How%20do%20you%20prevent%20brute-force%20attacks.md)
A brute-force attack is when someone tries thousands of passwords or OTPs repeatedly to break into an account.
We stop it using multiple layers, starting with strict rate limiting on login and OTP endpoints.
We also add temporary account lockouts or delays after several failed attempts, enforce strong passwords, and offer Multi-Factor Authentication (MFA).

**Hindi Recall:** Brute-force attack mein hacker baar-baar galat password ya OTP try karke account todne ki koshish karta hai.
Isse bachne ke liye login route par strict rate limiting aur kuch failed attempts ke baad temporary lockout lagate hain.
Strong password policy, CAPTCHA aur MFA is security ko aur mazboot banate hain.

### 106. [S15. How do you validate and sanitize user input?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S15%20-%20How%20do%20you%20validate%20and%20sanitize%20user%20input.md)
Validation means checking that user input matches the rules we expect, like type, format, and length, and rejecting bad requests with a `400` error.
Sanitization means cleaning the input, such as trimming spaces or escaping unsafe characters, before saving or using it.
In Express, we do both on the server side using libraries like `zod`, `joi`, or `express-validator` across `req.body`, `req.params`, and `req.query`.

**Hindi Recall:** Validation ka matlab hai check karna ki input sahi format aur rules ke mutabik hai ya nahi, warna error return karna.
Sanitization ka matlab hai input ko clean karna, jaise extra spaces hatana ya unsafe characters escape karna.
Backend par `zod`, `joi`, ya `express-validator` se hamesha validate aur sanitize karna chahiye.

### 107. [S16. What is CORS and how does it work in Node.js and Express?](../Backend/Node/Answers/12%20-%20Authentication%20and%20Security/S16%20-%20What%20is%20CORS%20and%20how%20does%20it%20work%20in%20Node.js%20and%20Express.md)
**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism that blocks a frontend (like `http://localhost:3000`) from reading responses from a different **origin** (different scheme, domain, or port, like `http://localhost:5000`) unless the backend explicitly allows it via HTTP response headers like `Access-Control-Allow-Origin`. In Express.js, we configure the `cors` middleware to whitelist trusted frontend domains, allowed HTTP methods, and `credentials: true` when sending cookies or `Authorization` headers.

**Hindi Recall:** CORS ek browser security rule hai jo alag domain/port wale frontend ko backend API access karne se rokti hai jab tak server `Access-Control-Allow-Origin` header na bheje. Express mein `cors` middleware lagakar exact frontend URLs whitelist karte hain (aur `credentials: true` ke saath `'*'` nahi lagate).

## 13 - MongoDB and Mongoose

### 108. [M1. What is Mongoose?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M01%20-%20What%20is%20Mongoose.md)
Mongoose is an ODM (Object Data Modeling) library that connects Node.js to MongoDB.
MongoDB is schema-less by default, so Mongoose adds structure with schemas, types, and validation.
It also gives us models with easy methods like `find()` and `create()`, plus hooks and `populate()`.
In short, MongoDB stores the data, and Mongoose manages the rules and queries in Node.js.

**Hindi Recall:** Mongoose Node.js aur MongoDB ke liye ek ODM library hai jo schema aur validation add karti hai.
Isse CRUD queries, hooks aur relations handle karna bahut easy ho jaata hai.

### 109. [M2. What is the difference between Schema and Model?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M02%20-%20Difference%20between%20Schema%20and%20Model.md)
A Schema is just the blueprint that defines what fields a document will have, along with their types and validation rules.
A Model is the class created from that schema, and it is connected to a real MongoDB collection.
You cannot query the database using a Schema alone — you need a Model to run methods like `find()` or `create()`.
Think of it like this: Schema is the plan, Model is the factory, and Document is the actual record.

**Hindi Recall:** Schema sirf ek blueprint hai jo batata hai document mein kaunse fields aur rules honge.
Model usi schema se banta hai aur actual MongoDB collection par CRUD queries chalane ke kaam aata hai.

### 110. [M3. What is MongoDB Aggregation?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M03%20-%20What%20is%20MongoDB%20Aggregation.md)
Aggregation is a way to process and transform data in MongoDB step by step using a pipeline.
Documents pass through stages like filtering, grouping, sorting, or joining with another collection.
Each stage takes the output of the previous stage and passes its result to the next one.
It is similar to using `WHERE`, `GROUP BY`, and `JOIN` together in SQL, and it runs directly inside the database.

**Hindi Recall:** Aggregation MongoDB ka ek step-by-step pipeline hai jisme data filter, group, sort aur join hota hai.
Har stage pichle stage ka output leta hai, aur poori calculation database ke andar fast hoti hai.

### 111. [M4. What is Indexing in MongoDB?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M04%20-%20What%20is%20Indexing%20in%20MongoDB.md)
An index is a sorted data structure (B-tree) that helps MongoDB find documents fast without reading the whole collection.
Without an index, MongoDB checks every document one by one, which is called a collection scan (`COLLSCAN`).
With an index, it jumps straight to matching records (`IXSCAN`), just like using the index page of a book.
The trade-off is that indexes make reads much faster, while writes become slightly slower because the index also updates.

**Hindi Recall:** Index ek B-tree structure hai jo MongoDB ko bina poora collection scan kiye fast data dhoondhne deta hai.
Reads bahut fast ho jaate hain, lekin zyada indexes se writes thode slow hote hain aur extra storage lagta hai.

### 112. [M5. What is Compound Index?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M05%20-%20What%20is%20Compound%20Index.md)
A compound index is a single index built on two or more fields together in a specific order.
It speeds up queries that filter or sort by multiple fields at the same time.
Field order matters a lot because MongoDB can only use the index if your query starts with the leftmost prefix fields.
A good rule of thumb for ordering fields is **ESR**: Equality fields first, Sort fields second, and Range fields last.

**Hindi Recall:** Compound index do ya zyada fields par ek saath banta hai aur multi-field queries ko fast karta hai.
Isme field order zaroori hai: query mein leftmost prefix hona chahiye aur best order ESR (Equality, Sort, Range) hota hai.

### 113. [M6. What is Population in Mongoose?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M06%20-%20What%20is%20Population%20in%20Mongoose.md)
Population is Mongoose's way of replacing a stored `ObjectId` reference with the actual document from another collection.
For example, if a Post only stores the author's `userId`, calling `.populate('author')` fetches the full User details automatically.
Under the hood, MongoDB does not do a native SQL join here — Mongoose runs an extra query behind the scenes and merges the data.
You can also pass field names to `.populate()` so you only fetch what you need, like just the author's `name`.

**Hindi Recall:** Population ek saved `ObjectId` reference ko doosre collection ke actual document se replace kar deta hai.
Mongoose background mein ek extra query chalake data merge karta hai, isliye zaroori fields hi select karne chahiye.

### 114. [M7. What is the difference between find() and findOne()?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M07%20-%20Difference%20between%20find()%20and%20findOne().md)
`find()` searches for all documents that match a condition and always returns an array.
`findOne()` stops at the very first matching document and returns a single object, or `null` if nothing matches.
Use `find()` when you want a list of items, and use `findOne()` when you only expect one record, like checking a user by email.
If `find()` finds no matches, it returns an empty array `[]`, which is truthy in JavaScript, whereas `findOne()` returns `null`.

**Hindi Recall:** `find()` saare matching documents ka array return karta hai (match na mile toh `[]`), aur `findOne()` sirf pehla document return karta hai (na mile toh `null`).
List ke liye `find()` use karein aur single record (jaise email lookup) ke liye `findOne()`.

### 115. [M8. What is the difference between updateOne() and findOneAndUpdate()?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M08%20-%20Difference%20between%20updateOne()%20and%20findOneAndUpdate().md)
Both methods update a single matching document atomically, and the main difference is what they return.
`updateOne()` only returns a summary object with counts like `matchedCount` and `modifiedCount`, not the document itself.
`findOneAndUpdate()` actually returns the document — by default the old one, or the updated one if you pass `{ new: true }`.
So use `updateOne()` when you just want to update data quickly, and `findOneAndUpdate()` when you need the updated record back.

**Hindi Recall:** Dono ek document update karte hain, farq return value mein hai: `updateOne()` sirf counts deta hai, document nahi.
`findOneAndUpdate()` `{ new: true }` ke saath directly updated document return karta hai, jisse extra `find` query bachti hai.

### 116. [M9. What is lean() in Mongoose?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M09%20-%20What%20is%20lean()%20in%20Mongoose.md)
Normally, Mongoose converts database results into heavy Mongoose Documents that include methods like `.save()`, getters, and change tracking.
When you add `.lean()` to a query, Mongoose skips all that wrapping and returns plain, lightweight JavaScript objects.
This makes read queries much faster and uses a lot less memory on your Node.js server.
You should use `.lean()` on read-only `GET` APIs, and skip it when you plan to edit the document and call `.save()`.

**Hindi Recall:** `.lean()` Mongoose ko bolta hai ki heavy Document wrapper mat banao, seedha plain JavaScript object return karo.
Isse read queries fast hoti hain aur memory bachti hai, bas `.save()` aur virtuals kaam nahi karte.

### 117. [M10. What is select() in Mongoose?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M10%20-%20What%20is%20select()%20in%20Mongoose.md)
`.select()` lets you choose exactly which fields to include or exclude in a Mongoose query result.
Instead of fetching an entire large document, you only pull the fields your API actually needs.
This reduces network traffic, saves memory, and protects sensitive fields like `password` from being sent by mistake.
You can pass space-separated field names like `'name email'`, or put a minus sign like `'-password'` to hide a field.

**Hindi Recall:** `.select()` batata hai ki query result mein kaunse fields rakhne hain aur kaunse hatane hain (projection).
Ye bandwidth bachata hai aur `password` jaise sensitive fields ko leak hone se rokta hai.

### 118. [M11. What are MongoDB Transactions?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M11%20-%20What%20are%20MongoDB%20Transactions.md)
MongoDB transactions let you group multiple reads and writes across different documents or collections into one all-or-nothing operation.
If every operation succeeds, everything is saved together; if any single step fails, all changes are rolled back.
Updating a single document in MongoDB is already atomic, so you only need transactions for multi-document updates like a bank transfer.
Also, MongoDB transactions only work on a Replica Set or sharded cluster, not on a standalone single server.

**Hindi Recall:** Transaction ek se zyada documents ya collections par all-or-nothing (ACID) updates karne ke liye hota hai.
Single document update pehle se atomic hota hai, aur transactions chalane ke liye Replica Set zaroori hota hai.

### 119. [M12. What is Replica Set?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M12%20-%20What%20is%20Replica%20Set.md)
A Replica Set is a group of MongoDB servers that all store copies of the same data for high availability and automatic backup.
One server acts as the **Primary** and handles all writes, while the other servers act as **Secondaries** and copy changes continuously.
If the Primary crashes, the remaining servers hold a quick election and automatically promote a Secondary to become the new Primary.
This keeps your application running with almost zero downtime even if a server fails.

**Hindi Recall:** Replica Set MongoDB servers ka ek group hai jisme har server par same data ki copy rehti hai.
Ek Primary node writes leta hai aur Secondaries usko copy karte hain; Primary down hone par automatic failover ho jaata hai.
High availability aur MongoDB transactions ke liye Replica Set zaroori hota hai.

### 120. [M13. What is Sharding?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M13%20-%20What%20is%20Sharding.md)
Sharding is how MongoDB scales horizontally by splitting a huge dataset across multiple servers instead of buying one giant machine.
Each server group (called a **shard**) holds only a portion of the data, divided using a field called the **shard key**.
A router named `mongos` sits in front and sends each query directly to the right shard.
While a Replica Set copies the same data for safety, Sharding splits data across machines to handle massive storage and write traffic.

**Hindi Recall:** Sharding horizontal scaling ka tarika hai jisme bada data alag-alag servers (shards) mein baant diya jaata hai.
`mongos` router shard key ke hisaab se query sahi shard par bhejta hai, jisse storage aur write speed dono scale hoti hain.
Replication safety ke liye data copy karta hai, jabki Sharding scale ke liye data split karta hai.

### 121. [M14. How do you optimize MongoDB queries?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M14%20-%20How%20do%20you%20optimize%20MongoDB%20queries.md)
First, add proper indexes on the fields you filter and sort on so MongoDB avoids scanning the whole collection.
Second, use `.select()` to fetch only needed fields and `.lean()` on read queries to skip Mongoose Document overhead.
Third, avoid deep `.skip()` for pagination and use cursor pagination (like `_id < lastId`) instead.
Finally, inspect slow queries with `.explain('executionStats')` and put `$match` early in aggregation pipelines.

**Hindi Recall:** MongoDB queries fast karne ke liye sahi indexes lagayein, `.select()` + `.lean()` use karein aur `.explain()` se check karein.
Deep pagination ke liye `.skip()` ki jagah cursor (`$lt: lastId`) use karein aur aggregation mein `$match` sabse pehle rakhein.

### 122. [M15. What is Connection Pooling?](../Backend/Node/Answers/13%20-%20MongoDB%20and%20Mongoose/M15%20-%20What%20is%20Connection%20Pooling.md)
Connection pooling keeps a pool of pre-opened, reusable MongoDB connections ready inside your Node.js app.
Opening a brand-new database connection on every HTTP request is very slow because of TCP, TLS, and auth handshakes.
With a pool, each query simply borrows an idle connection, runs the query, and returns it to the pool right away.
This reduces latency, saves CPU, and prevents your app from overloading MongoDB with too many open sockets.

**Hindi Recall:** Connection pooling pehle se open reusable database connections ka ek group maintain karta hai taaki har request par naya connection na banana pade.
Isse response fast hota hai aur DB overload nahi hota — hamesha app startup par ek baar connect karein.

## 14 - Microservices Architecture

### 123. [MS1. What are Microservices?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS01%20-%20What%20are%20Microservices.md)
Microservices is a way of building a big application by splitting it into small, independent services. Each service handles one specific job, like users, orders, or payments, and has its own database. Because they are separate, you can update, deploy, or scale one service without touching the others. They talk to each other over the network using APIs or messages.

**Hindi Recall:** Microservices matlab ek badi app ko chhoti-chhoti independent services mein tod dena.
Har service ka apna kaam aur apna database hota hai, aur wo alag se deploy aur scale ho sakti hai.
Jaise food court mein alag stalls hote hain — ek stall band ho to baaki chalti rehti hain.

### 124. [MS2. What is Monolithic Architecture?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS02%20-%20What%20is%20Monolithic%20Architecture.md)
A monolithic architecture means the entire application is built as one single codebase and deployed as one single unit. All features like login, products, orders, and payments live inside the same project and usually share one database. Because everything runs together, it is simple to start, test, and deploy in the beginning. However, as the app grows very large, even a small change requires rebuilding and redeploying the whole app.

**Hindi Recall:** Monolith matlab poori application ek hi codebase aur ek hi server process mein hoti hai.
Shuruat mein banana aur test karna bahut aasan hota hai kyunki sab kuch ek jagah rehta hai.
Lekin app badi hone par ek chhota change karne ke liye bhi poori app dobara deploy karni padti hai.

### 125. [MS3. What is the difference between Monolithic and Microservices Architecture?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS03%20-%20Difference%20between%20Monolithic%20and%20Microservices%20Architecture.md)
In a monolith, all features sit inside one codebase, share one database, and get deployed together as one app. In microservices, each feature is a separate small app with its own database and its own deployment. A monolith is easier to build and test at the start, while microservices make it easier for big teams to scale and ship updates independently. The trade-off is that microservices add more setup and network complexity.

**Hindi Recall:** Monolith mein sab kuch ek code aur ek database mein chalta hai, jabki microservices mein har feature alag service aur alag database hota hai.
Monolith start karne ke liye simple hai, par badi team aur high scale ke liye microservices better hote hain.

### 126. [MS4. What are the advantages and disadvantages of Microservices?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS04%20-%20Advantages%20and%20disadvantages%20of%20Microservices.md)
The main advantage of microservices is independence — teams can build, deploy, and scale each service separately, and if one service crashes, the rest of the app keeps running. You can also choose the best language or database for each service. The main disadvantage is complexity — managing many servers, network delays, debugging across services, and keeping data in sync is much harder than in a monolith.

**Hindi Recall:** Microservices ke bade faide hain: alag scaling, fast deployment, aur ek service fail hone par poori app band na hona.
Nuksan ye hai ki setup, monitoring, debugging aur alag databases ko sync rakhna kaafi complex ho jata hai.

### 127. [MS5. When should we use Microservices?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS05%20-%20When%20should%20we%20use%20Microservices.md)
You should use microservices only when your app and team are big enough that a monolith starts slowing everyone down. They make sense when different parts of the app need to scale differently, when multiple teams want to release features independently, or when different tasks need different tech stacks. For a startup, small team, or simple app, it is much better to start with a clean monolith and split later if needed.

**Hindi Recall:** Microservices tab use karo jab team badi ho, alag features ko alag scale chahiye ho, aur teams ko independent deploy karna ho.
Chhoti team ya naye startup ke liye hamesha simple monolith se shuru karna best rehta hai.

### 128. [MS6. What is API Gateway?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS06%20-%20What%20is%20API%20Gateway.md)
An API Gateway is the single front door for all client requests entering a microservices system. Instead of the frontend calling 10 different service URLs directly, it calls only the API Gateway, which forwards each request to the right service. It also handles common rules like checking login tokens, rate limiting, and logging in one central place.

**Hindi Recall:** API Gateway saare microservices ka ek main gate ya front door hota hai.
Client sirf Gateway ko request bhejta hai, aur Gateway auth aur rate limit check karke request sahi service ko bhej deta hai.
Jaise hotel ka reception desk saari requests sahi department tak pahunchata hai.

### 129. [MS7. What is Service Discovery?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS07%20-%20What%20is%20Service%20Discovery.md)
Service Discovery is how microservices automatically find each other's current IP address and port without hardcoding them. In cloud systems, containers constantly restart or scale up and down, so their IP addresses keep changing. A Service Registry keeps a live list of where every healthy service is running so other services can always find it by name.

**Hindi Recall:** Cloud mein services baar-baar restart aur scale hoti hain, isliye unka IP address badalta rehta hai.
Service Discovery ek live phonebook ki tarah kaam karta hai jisse ek service doosri service ko naam se dhoondh leti hai, bina IP hardcode kiye.

### 130. [MS8. What is Service-to-Service Communication?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS08%20-%20What%20is%20Service-to-Service%20Communication.md)
Service-to-service communication is how microservices talk to each other to complete a user request. There are two main styles: synchronous, where Service A calls Service B and waits for an immediate answer, and asynchronous, where Service A drops a message in a queue and moves on. You use synchronous when you need data right away, and asynchronous for background tasks like sending emails.

**Hindi Recall:** Jab ek microservice doosri microservice se baat karti hai to use service-to-service communication kehte hain.
Turant jawab chahiye to synchronous (phone call jaisa REST/gRPC), aur kaam baad mein ho sakta hai to asynchronous (message queue) use karte hain.

### 131. [MS9. How do Microservices communicate with each other?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS09%20-%20How%20do%20Microservices%20communicate%20with%20each%20other.md)
Microservices mainly communicate directly over HTTP or gRPC when they need an instant answer, or through message brokers like RabbitMQ and Kafka when work can happen in the background. REST over HTTP is the easiest and most popular choice for normal APIs, while gRPC is used when very high speed is needed between internal services. Message brokers are chosen when services should stay independent and not wait on each other.

**Hindi Recall:** Microservices aapas mein turant reply ke liye REST ya gRPC se baat karti hain, aur background ya event-based kaam ke liye RabbitMQ ya Kafka use karti hain.
Simple APIs ke liye REST, fast internal calls ke liye gRPC, aur decoupled flows ke liye queues best rehti hain.

### 132. [MS10. What is Message Queue?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS10%20-%20What%20is%20Message%20Queue.md)
A Message Queue is a temporary waiting line that holds messages sent by one service until another service is ready to process them. The sender (producer) puts a job into the queue and immediately moves on without waiting. The receiver (consumer) picks up jobs one by one at its own speed, which protects your system from crashing during sudden traffic spikes.

**Hindi Recall:** Message Queue ek waiting line ya buffer hoti hai jo do services ke beech messages hold karti hai.
Sender kaam daal ke free ho jata hai aur receiver apni speed se messages process karta hai — isse heavy traffic mein system crash nahi hota.

### 133. [MS11. What is RabbitMQ?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS11%20-%20What%20is%20RabbitMQ.md)
RabbitMQ is a popular message broker that delivers messages reliably from one microservice to another. A producer sends a message to an Exchange, which uses simple routing rules to place it into the right Queue for a consumer. Once the consumer finishes the task and sends an acknowledgment, RabbitMQ deletes the message. It is ideal for background jobs, task queues, and smart routing.

**Hindi Recall:** RabbitMQ ek smart message broker hai jo messages ko rules ke hisab se sahi queue tak pahunchata hai.
Ismein Exchange post office ki tarah kaam karta hai aur kaam complete hone (ack) par message queue se delete ho jata hai — background jobs ke liye best hai.

### 134. [MS12. What is Apache Kafka?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS12%20-%20What%20is%20Apache%20Kafka.md)
Apache Kafka is a high-speed distributed platform built for handling huge streams of events in real time. Unlike a basic queue that deletes a message after one service reads it, Kafka keeps events saved in a log inside Topics for days or weeks. Multiple services can read the same events independently at their own pace using a bookmark called an offset.

**Hindi Recall:** Apache Kafka ek super-fast event streaming platform hai jo bade data aur real-time events ke liye use hota hai.
Ismein messages padhne ke baad delete nahi hote balki log mein save rehte hain, aur har service apne bookmark (offset) se apni speed par padh sakti hai.

### 135. [MS13. What is Event-Driven Architecture?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS13%20-%20What%20is%20Event-Driven%20Architecture.md)
Event-Driven Architecture is a design where services communicate by announcing events whenever something important happens, such as "Order Placed" or "Payment Failed." The service announcing the event does not know or care which other services are listening. Any interested service can subscribe to that event and react on its own, keeping everything loosely coupled and easy to expand.

**Hindi Recall:** Event-Driven Architecture mein ek service kuch hone par sirf ek event announce kar deti hai, jaise "OrderPlaced".
Jis service ko us event se kaam hai wo khud sun ke apna kaam kar leti hai — isse services ek doosre par dependent nahi rehti.

### 136. [MS14. What is Circuit Breaker Pattern?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS14%20-%20What%20is%20Circuit%20Breaker%20Pattern.md)
A Circuit Breaker stops your service from repeatedly calling another service that is already down or very slow. Just like a safety switch in your house, if too many calls fail, it "trips open" and immediately returns a quick error or fallback instead of waiting. After a short cooldown, it allows one or two test calls through, and if they succeed, it goes back to normal.

**Hindi Recall:** Circuit Breaker ghar ke MCB switch ki tarah kaam karta hai — jab koi service baar-baar fail ho rahi ho to ye calls rok deta hai.
Isse system wait karne mein hang nahi hota, aur thodi der baad ek test call bhej ke check karta hai ki service theek hui ya nahi.

### 137. [MS15. What is Retry Pattern?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS15%20-%20What%20is%20Retry%20Pattern.md)
The Retry Pattern means automatically trying a failed network call again a few times before giving up. Often a request fails only because of a brief network glitch or a server restarting for a second. Instead of retrying non-stop right away, we add a growing delay between tries and stop after a small limit like 3 attempts.

**Hindi Recall:** Retry Pattern matlab agar koi call chhoti network glitch se fail ho jaye to thoda ruk kar 2–3 baar dobara try karna.
Har retry mein gap badhana chahiye (exponential backoff), aur dhyaan rakhna chahiye ki retry se duplicate payment ya order na ban jaye.

### 138. [MS16. What is Saga Pattern?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS16%20-%20What%20is%20Saga%20Pattern.md)
The Saga Pattern manages a multi-step business flow across multiple microservices without locking all databases together. Each service saves its own change locally and triggers the next step. If any later step fails, the Saga runs "undo" actions (called compensating transactions) in reverse order to roll back earlier changes.

**Hindi Recall:** Microservices mein ek saath sab database lock nahi kar sakte, isliye Saga Pattern use hota hai.
Har service apna local kaam karti hai, aur agar aage koi step fail ho jaye to pichle saare steps ko reverse (undo) kar diya jata hai — jaise flight cancel karna agar hotel na mile.

### 139. [MS17. What is Distributed Logging?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS17%20-%20What%20is%20Distributed%20Logging.md)
Distributed logging means collecting logs from every microservice into one central place so you can search them together. Since one user request may travel through 5 or 10 containers, logging into each server manually is impossible. By attaching a unique Request ID (Correlation ID) to every log line, you can filter once and trace the whole story of a request in seconds.

**Hindi Recall:** Jab 10 microservices alag servers par chal rahi hon to har jagah jaake logs dekhna mushkil hota hai.
Distributed logging saare logs ko ek central dashboard (jaise ELK ya Loki) mein ikattha karta hai, aur ek Request ID se poori request ke logs ek saath mil jate hain.

### 140. [MS18. What is Distributed Tracing?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS18%20-%20What%20is%20Distributed%20Tracing.md)
Distributed tracing follows a single user request as it hops across multiple microservices and records how long each step took. Every request gets a unique Trace ID, and each service or database call is saved as a Span with its start and end time. This gives you a clear timeline so you can immediately spot which service is causing a slowdown or error.

**Hindi Recall:** Distributed tracing ek single request ka poora rasta aur har service par laga time track karta hai.
Isse ek timeline chart milta hai jisse turant pata chal jata hai ki request kis service ya query ki wajah se slow hui.

### 141. [MS19. How do you handle authentication in Microservices?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS19%20-%20How%20do%20you%20handle%20authentication%20in%20Microservices.md)
The most common way is to log the user in once via an Auth Service and issue a signed JWT token. Whenever the client sends a request, the API Gateway validates that JWT and forwards it (or the user's ID and role) to internal microservices. Each service can then verify the token locally without calling the Auth database on every single request.

**Hindi Recall:** Microservices mein user ek baar login karta hai aur use ek JWT token milta hai.
API Gateway gate par hi token check kar leta hai aur aage services ko bhej deta hai — har service baar-baar database check kiye bina user ko pehchan leti hai.

### 142. [MS20. How do you handle distributed transactions?](../Backend/Node/Answers/14%20-%20Microservices%20Architecture/MS20%20-%20How%20do%20you%20handle%20distributed%20transactions.md)
Because every microservice owns its own database, you cannot lock all databases together in one single transaction. Instead, we use the Saga Pattern so each service commits its own local change and runs an undo step if a later service fails. We also pair this with the Outbox Pattern and idempotent APIs so events are never lost or processed twice.

**Hindi Recall:** Alag-alag databases par ek saath ACID transaction chalana mushkil aur slow hota hai, isliye Saga Pattern use karte hain.
Saath mein Outbox Pattern (data aur event ek saath save karna) aur Idempotency (duplicate na ho) lagate hain taaki data hamesha safe rahe.

## 15 - Performance and Scalability

### 143. [P1. How do you optimize Node.js application performance?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P01%20-%20How%20do%20you%20optimize%20Node.js%20application%20performance.md)
To optimize a Node.js app, I first measure where it is slow instead of guessing. Then I keep the event loop free by avoiding sync functions and moving heavy CPU work to Worker Threads or background queues. Next, I optimize database queries with indexes, use Redis for caching, and run independent async calls in parallel with `Promise.all()`. Finally, I use PM2 cluster mode to utilize all CPU cores and enable response compression.

**Hindi Recall:** Node.js app ko fast banane ke liye pehle measure karo ki app kahan slow hai, phir event loop ko free rakho (sync calls mat use karo).
Database mein indexes aur `.lean()` lagao, repeated data ko Redis mein cache karo, aur `Promise.all()` se async kaam ek saath chalao.
Saare CPU cores use karne ke liye PM2 cluster mode lagao aur heavy kaam Worker Threads ya queue mein bhejo.

### 144. [P2. How do you improve API response time?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P02%20-%20How%20do%20you%20improve%20API%20response%20time.md)
Most slow APIs are caused by slow database queries, so I start by adding proper indexes and fetching only the fields I actually need. I also avoid N+1 query loops, add pagination for large lists, and cache frequently requested data in Redis. If an endpoint makes multiple independent calls, I run them in parallel using `Promise.all()`. Finally, I move slow tasks like sending emails or generating PDFs to a background queue so the user gets an instant response.

**Hindi Recall:** API fast karne ke liye sabse pehle database queries sudharo — indexes lagao, sirf zaroori fields mango (`.select()`), aur pagination use karo.
Bar-bar mangne wala data Redis mein cache karo aur independent calls ko `Promise.all()` se parallel chalao.
Email bhejne ya PDF banane jaise slow kaam background queue mein daal do taaki user ko turant response mile.

### 145. [P3. How do you handle a large number of concurrent requests?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P03%20-%20How%20do%20you%20handle%20a%20large%20number%20of%20concurrent%20requests.md)
Node.js handles many concurrent requests naturally because its event loop is non-blocking, as long as we avoid slow synchronous code. Under heavy traffic, I run the app in PM2 cluster mode across all CPU cores and place a load balancer in front of multiple server instances. I also use Redis caching to reduce database load, configure database connection pooling, and push sudden write spikes into a message queue. To protect the server from overload, I add rate limiting and request size limits.

**Hindi Recall:** Zyada traffic handle karne ke liye event loop ko block mat hone do aur PM2 cluster + load balancer se multiple instances chalao.
Redis caching se database ka load kam karo, connection pooling set karo, aur heavy kaam queue mein bhejo.
Server ko safe rakhne ke liye rate limiting aur request size limits zaroor lagao.

### 146. [P4. What is Clustering in Node.js?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P04%20-%20What%20is%20Clustering%20in%20Node.js.md)
Normally, a single Node.js process runs on only one CPU core, leaving the other cores unused. Clustering lets you run multiple copies of your Node.js app — called workers — on the same port, usually one worker per CPU core. A primary process manages these workers, shares incoming traffic among them, and restarts any worker that crashes. In production, we usually use PM2 cluster mode instead of writing raw cluster code.

**Hindi Recall:** Ek Node.js process sirf 1 CPU core use karta hai, isliye multi-core server par baaki cores khali rehte hain.
Clustering se ek hi port par multiple worker processes chalte hain (har core ke liye ek) aur crash hone par auto-restart hote hain.
Production mein PM2 (`-i max`) use hota hai, aur workers memory share nahi karte isliye sessions Redis mein rakhte hain.

### 147. [P5. What is Load Balancing?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P05%20-%20What%20is%20Load%20Balancing.md)
Load balancing means spreading incoming user traffic across multiple backend servers so no single server gets overloaded. A load balancer like Nginx or AWS ALB sits in front of your Node.js servers and forwards each request to a healthy instance. If one server goes down, the load balancer automatically stops sending traffic to it and routes users to the remaining servers. This improves reliability, capacity, and lets us deploy updates without downtime.

**Hindi Recall:** Load balancing ka matlab incoming traffic ko ek se zyada backend servers mein baantna hai taaki ek server par saara load na aaye.
Nginx ya AWS ALB jaise load balancer health checks karte hain aur agar ek server down ho jaye to traffic doosre server par bhej dete hain.
Best practice hai ki app ko stateless rakho (JWT + Redis) taaki koi bhi server kisi bhi user ki request handle kar sake.

### 148. [P6. What is Caching?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P06%20-%20What%20is%20Caching.md)
Caching means storing a copy of frequently used data in a fast place like RAM or Redis so the app does not have to fetch it from the database every time. When a request arrives, we check the cache first; if the data is there, we return it in milliseconds. If it is not there, we read it from the database, save it in the cache with an expiry time, and return it. We also delete or update the cache whenever the original data changes so users never see stale data.

**Hindi Recall:** Caching ka matlab bar-bar padhe jaane wale data ki copy fast memory (jaise Redis ya RAM) mein rakhna hai taaki har baar DB query na karni pade.
Sabse common tareeka Cache-Aside hai: pehle cache check karo, na mile to DB se laake TTL ke saath save karo.
Jab data update ya delete ho, tab cache key bhi delete kar do taaki user ko purana data na dikhe.

### 149. [P7. What is Redis and why is it used?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P07%20-%20What%20is%20Redis%20and%20why%20is%20it%20used.md)
Redis is a very fast, open-source database that stores data in RAM instead of on disk. Because it works in memory, reads and writes happen in less than a millisecond. In Node.js applications, we mainly use Redis for caching API responses, storing shared user sessions across multiple servers, rate limiting, and running background job queues like BullMQ. It also supports automatic key expiry (TTL), which makes it ideal for temporary data like OTPs and tokens.

**Hindi Recall:** Redis ek super-fast in-memory store hai jo data ko disk ke bajaye RAM mein rakhta hai aur sub-millisecond speed deta hai.
Node.js mein ye sirf caching ke liye nahi, balki shared sessions, rate limiting, OTPs (TTL ke saath), BullMQ queues aur Socket.IO sync ke liye bhi use hota hai.
Multiple servers ke beech shared data rakhne ke liye Redis sabse best choice hai.

### 150. [P8. How do you identify a slow API?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P08%20-%20How%20do%20you%20identify%20a%20slow%20API.md)
To find a slow API, I first log request durations or check an APM tool like Datadog or New Relic, looking at p95 and p99 response times instead of averages. Once I know which endpoint is slow, I check where the time is spent: database, external APIs, or Node.js CPU. I run MongoDB's `.explain()` to catch missing indexes, check logs for N+1 queries or slow third-party calls, and monitor event loop delay to see if sync code is blocking the server.

**Hindi Recall:** Slow API dhundhne ke liye pehle request timing logs aur APM tools mein p95/p99 latency check karo (sirf average nahi).
Phir dekho time kahan lag raha hai: DB slow hai to `.explain()` se missing index (`COLLSCAN`) ya N+1 pakdo, ya external API timeout check karo.
Agar poora server slow ho raha hai to event loop lag ya `clinic doctor` se blocking sync code check karo.

### 151. [P9. How do you identify memory leaks?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P09%20-%20How%20do%20you%20identify%20memory%20leaks.md)
In a healthy Node.js app, memory goes up during traffic and drops back down after garbage collection. If memory keeps climbing steadily and never drops back down, that signals a memory leak. To find the exact cause, I run the app with `node --inspect`, open Chrome DevTools Memory tab, and take two or three heap snapshots while sending traffic. Comparing those snapshots shows which objects keep growing and what code is still holding onto them.

**Hindi Recall:** Memory leak check karne ke liye `process.memoryUsage()` se `heapUsed` track karo — agar memory barhti ja rahi hai aur garbage collection ke baad neeche nahi aati, to leak hai.
`node --inspect` aur Chrome DevTools mein load ke dauran 2–3 heap snapshots lekar compare karo ki kaunse objects free nahi ho rahe.
Common galtiyan hain: unlimited global cache, listeners ya `setInterval` clear na karna, aur unclosed streams.

### 152. [P10. How do you scale a Node.js application?](../Backend/Node/Answers/15%20-%20Performance%20and%20Scalability/P10%20-%20How%20do%20you%20scale%20a%20Node.js%20application.md)
I scale a Node.js app step by step instead of over-engineering early. First, I optimize slow database queries and use PM2 cluster mode so one machine uses all its CPU cores. Next, I make the app stateless by moving user sessions to Redis and file uploads to S3, which lets me scale horizontally by adding more servers behind a load balancer. Finally, I add Redis caching, background queues for heavy jobs, and database read replicas as traffic grows.

**Hindi Recall:** Node.js app ko scale karne ke liye pehle queries optimize karo aur PM2 cluster mode se ek machine ke saare cores use karo.
Phir app ko stateless banao (sessions Redis mein, files S3 par) aur load balancer ke peeche multiple servers (horizontal scaling) add karo.
Heavy kaam queues mein offload karo aur database ke liye Redis caching, connection pooling aur read replicas use karo.

## 16 - Testing, Deployment and Production

### 153. [T1. What is Unit Testing?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T01%20-%20What%20is%20Unit%20Testing.md)
Unit testing means testing one small piece of code, like a single function or service method, completely on its own. We do not connect to a real database or call real external APIs; instead, we replace those dependencies with fake mocks. Because nothing touches the network or disk, unit tests run in milliseconds and give the same result every time. They help us catch logic bugs early before code reaches production.

**Hindi Recall:** Unit testing ka matlab code ke ek chhote hisse (ek single function ya service method) ko alag se test karna hai.
Isme real database ya external API use nahi karte, balki unhe mock kar dete hain taaki tests milliseconds mein aur reliably chalein.
Ye business logic aur calculations ke bugs jaldi pakadne ke liye best hai.

### 154. [T2. What is Integration Testing?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T02%20-%20What%20is%20Integration%20Testing.md)
Integration testing checks how multiple parts of your application work together as a complete flow. In Node.js, this usually means sending an HTTP request through an Express route, middleware, and controller, and reading or saving to a real test database. It catches bugs that unit tests miss, like wrong middleware order, broken MongoDB queries, or wrong HTTP status codes. We always run integration tests against an isolated test database, never production.

**Hindi Recall:** Integration testing mein app ke multiple parts (route, middleware, controller aur real test database) ko ek saath test karte hain.
Ye un bugs ko pakadta hai jo unit tests chhod dete hain, jaise galat DB query, middleware order ya galat status code.
Iske liye hamesha alag test database use karte hain aur har test ke baad data clean karte hain.

### 155. [T3. What is Jest?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T03%20-%20What%20is%20Jest.md)
Jest is a popular all-in-one JavaScript testing framework used for Node.js and frontend apps. Instead of installing separate tools for running tests, making assertions, and mocking functions, Jest gives you everything in one package. It lets you organize tests with `describe` and `test`, check outputs with `expect`, mock modules with `jest.mock`, and generate coverage reports. It also supports `async/await` cleanly, which makes testing backend code simple.

**Hindi Recall:** Jest ek complete JavaScript testing framework hai jo test runner, `expect` assertions, mocking aur coverage sab ek saath deta hai.
Backend mein async/await functions aur Supertest ke saath ye sabse zyada use hota hai.
Database tests ke liye `jest --runInBand` use karte hain taaki tests ek ke baad ek chalein aur clash na hon.

### 156. [T4. What is Supertest?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T04%20-%20What%20is%20Supertest.md)
Supertest is a Node.js library used to test HTTP endpoints in Express applications. You pass your Express `app` directly into `request(app)`, send simulated `GET` or `POST` requests with headers and JSON data, and check the status code and response body. The best part is that you do not need to manually start a server on a fixed port — Supertest runs and closes it automatically. For this to work cleanly, we export `app` from `app.js` and keep `app.listen()` in `server.js`.

**Hindi Recall:** Supertest Express APIs ko test karne ki library hai jisme hum `request(app)` ko apna Express app pass karte hain.
Ye bina server ko manually port par start kiye HTTP requests bhejta hai aur status code, headers aur JSON body check karta hai.
Iske liye `app.js` ko `server.js` (`app.listen`) se alag rakhna zaroori hota hai.

### 157. [T5. How do you test Express APIs?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T05%20-%20How%20do%20you%20test%20Express%20APIs.md)
To test Express APIs properly, I first separate `app.js` from `server.js` so tests can import the Express app without starting the live server. Next, I connect to an isolated test database like `mongodb-memory-server`, clean the data after each test, and mock external APIs like email or Stripe. Using Jest and Supertest, I test each endpoint for the success case, validation errors (`400`), and auth rules (`401`/`403`), and confirm the database updated correctly.

**Hindi Recall:** Express APIs test karne ke liye pehle `app.js` aur `server.js` alag karte hain aur `mongodb-memory-server` jaisa isolated test DB setup karte hain.
Phir Jest aur Supertest se success (`200`/`201`), validation errors (`400`), aur auth/role checks (`401`/`403`) test karte hain.
External services ko mock karte hain aur HTTP response ke saath database update bhi check karte hain.

### 158. [T6. What is Docker?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T06%20-%20What%20is%20Docker.md)
Docker is a tool that packages your application code, the Node.js runtime, and all its dependencies into one portable container. Because everything needed to run the app lives inside that container, it behaves the exact same way on your laptop, staging, and production — solving the "it works on my machine" problem. A `Dockerfile` defines how to build the image, and containers are lightweight running instances of that image. Unlike virtual machines, containers share the host OS kernel, so they start in seconds and use much less memory.

**Hindi Recall:** Docker ek containerization tool hai jo aapke code, Node.js runtime aur saari dependencies ko ek portable container mein pack karta hai.
Isse app har machine (local, staging, production) par bilkul same chalta hai aur "works on my machine" problem khatam hoti hai.
Ye Virtual Machine se bahut fast aur halka hota hai kyunki ye host OS kernel share karta hai.

### 159. [T7. How do you deploy a Node.js application?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T07%20-%20How%20do%20you%20deploy%20a%20Node.js%20application.md)
To deploy a Node.js app to production, I set `NODE_ENV=production`, install only production packages with `npm ci --omit=dev`, and pass secrets via environment variables. I run the app using PM2 cluster mode or inside Docker containers so it uses all CPU cores and restarts automatically if it crashes. In front of Node, I put Nginx or a cloud load balancer to handle HTTPS and forward traffic safely. I also add a `/health` endpoint and handle `SIGTERM` for graceful shutdowns without dropping active requests.

**Hindi Recall:** Node.js app deploy karne ke liye `NODE_ENV=production` set karte hain aur PM2 cluster mode ya Docker se server run karte hain taaki crash hone par auto-restart ho.
Aage Nginx ya cloud load balancer lagate hain jo HTTPS handle karta hai aur traffic Node tak bhejta hai.
Zero-downtime deploy ke liye `/health` route aur `SIGTERM` graceful shutdown lagana zaroori hota hai.

### 160. [T8. What is CI/CD?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T08%20-%20What%20is%20CI-CD.md)
CI stands for Continuous Integration, which means every time you push code or open a pull request, an automated pipeline installs dependencies, checks linting, and runs all tests. This catches bugs before broken code gets merged into the main branch. CD stands for Continuous Delivery or Continuous Deployment, which automatically builds and ships verified code to staging or production. In Continuous Delivery, production release needs a manual approval click, while Continuous Deployment releases automatically.

**Hindi Recall:** CI (Continuous Integration) ka matlab har code push ya PR par automatically lint aur tests chalna hai taaki bug merge hone se pehle pakda jaaye.
CD ka matlab pass hua code automatically staging ya production par deploy hona hai.
Delivery mein production release ke liye manual approval hota hai, jabki Deployment mein sab kuch automatic hota hai.

### 161. [T9. How do you manage development and production environments?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T09%20-%20How%20do%20you%20manage%20development%20and%20production%20environments.md)
I keep the codebase identical across all environments and move every difference — like database URLs, ports, API keys, and CORS origins — into environment variables. Locally, I load them from a `.env` file using `dotenv` and commit only a safe `.env.example` template to Git. In production, secrets are injected securely by the cloud platform or Secrets Manager. At startup, I validate all required environment variables using Zod or Joi so the app fails immediately if anything is missing.

**Hindi Recall:** Dev aur production manage karne ke liye code same rakhte hain aur saari settings environment variables mein rakhte hain.
Local par `.env` file (`dotenv`) use karte hain, Git mein sirf `.env.example` rakhte hain, aur production mein cloud platform ya Secrets Manager se keys dete hain.
Startup par Zod se env vars validate karte hain taaki koi key missing ho to app turant bata de.

### 162. [T10. How do you implement logging in Node.js?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T10%20-%20How%20do%20you%20implement%20logging%20in%20Node.js.md)
In production, I avoid `console.log` because it lacks log levels and is hard to search across servers. Instead, I use a structured logger like Pino or Winston that writes logs in JSON format with levels like `info`, `warn`, and `error`. I attach a unique `requestId` to every HTTP request so I can trace one request end-to-end easily, and I redact sensitive fields like passwords and tokens. Logs go to `stdout` so tools like CloudWatch, Datadog, or ELK can collect and search them.

**Hindi Recall:** Production mein `console.log` ki jagah Pino ya Winston se JSON format mein structured logging karte hain.
Har request par ek unique `requestId` lagate hain aur log levels (`info`, `warn`, `error`) use karte hain taaki logs search karna aasaan ho.
Passwords ya tokens ko `redact` karke hide rakhte hain aur logs `stdout` par bhejte hain.

### 163. [T11. How do you debug production issues?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T11%20-%20How%20do%20you%20debug%20production%20issues.md)
In production, you never pause a live server with breakpoints because it blocks real users. Instead, I check monitoring dashboards first to see if it is a 5xx error spike, slow database query, high CPU, or rising memory. Then I take the `requestId` from the error and search our centralized logs and error tracker like Sentry to see the exact stack trace and request details. Once I find the root cause, I reproduce the bug safely in staging or locally, write a test for it, and deploy the fix.

**Hindi Recall:** Production mein breakpoints nahi lagate — pehle dashboards par error spike, latency ya memory check karte hain.
Phir `requestId` ki help se centralized logs aur Sentry mein exact error aur stack trace dekhte hain.
Root cause milne par bug ko local ya staging par reproduce karke test ke saath fix karte hain.

### 164. [T12. How do you monitor a Node.js application?](../Backend/Node/Answers/16%20-%20Testing%2C%20Deployment%20and%20Production/T12%20-%20How%20do%20you%20monitor%20a%20Node.js%20application.md)
Monitoring means continuously watching how healthy, fast, and stable your Node.js app is in real time. I track four main things: runtime metrics like CPU, memory, and event loop lag; API metrics like request rate, error rate, and p95/p99 latency; structured logs; and error tracking with tools like Sentry. I also expose `/health` and `/ready` endpoints so uptime tools and load balancers can verify that the app and database are working. Whenever errors spike or latency rises, alerts go straight to Slack or PagerDuty.

**Hindi Recall:** Monitoring ka matlab live app ki health, speed aur errors ko lagatar track karna hai.
Isme hum event loop lag, memory, p95 latency aur 5xx error rate dekhte hain (`prom-client` + Grafana, PM2, Sentry ya Datadog se).
Saath hi `/health` aur `/ready` endpoints par alerts lagate hain taaki koi problem aate hi Slack ya PagerDuty par notification mil jaaye.

## 17 - Project-Based Interview Questions

### 165. [PR1. Explain your Node.js project architecture.](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR01%20-%20Explain%20your%20Node.js%20project%20architecture.md)
In my project, we follow a clean layered architecture: Routes, Middlewares, Controllers, Services, and Models.
Each layer has one clear job, so HTTP handling stays separate from business logic and database queries.
We also split `app.js` for Express setup and `server.js` for starting the server and connecting to the database.
This keeps the code easy to read, test, and scale as new features are added.

**Hindi Recall:** Mere project mein layered architecture use hota hai: Routes, Middlewares, Controllers, Services aur Models.
Controller sirf request aur response sambhalta hai, main business logic Service mein hoti hai, aur database rules Model mein rehte hain.
`app.js` aur `server.js` alag rakhne se testing aur startup management dono clean rehte hain.

### 166. [PR2. Explain the complete request flow from frontend to backend.](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR02%20-%20Explain%20the%20complete%20request%20flow%20from%20frontend%20to%20backend.md)
In my project, a request starts from our React frontend using Axios, which attaches the JWT token in the header.
It first hits Nginx for HTTPS, then enters Express global middlewares for security headers, CORS, JSON parsing, and rate limiting.
Next, route middlewares verify the user token, check roles, and validate the input before calling the controller and service.
The service fetches or updates data in MongoDB or Redis and sends back JSON, or forwards any error to one central error handler.

**Hindi Recall:** Frontend se request Axios ke saath JWT lekar Nginx ke through Express mein aati hai.
Pehle security aur rate-limit middlewares chalte hain, phir auth, role aur input validation check hota hai.
Baad mein Controller aur Service MongoDB/Redis se kaam karke JSON bhejte hain, aur error aane par central error handler use sambhalta hai.

### 167. [PR3. How do you implement Login and Registration?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR03%20-%20How%20do%20you%20implement%20Login%20and%20Registration.md)
In my project, for registration, we validate the email and password first, check if the email already exists, and save only allowed fields.
We hash the password using `bcrypt` inside a Mongoose pre-save hook so plain passwords are never stored.
For login, we fetch the user along with the hidden password hash, verify it with `bcrypt.compare`, and return one generic error if anything fails.
Once verified, we issue a short-lived access token and store the refresh token in an `httpOnly` cookie.

**Hindi Recall:** Registration mein pehle input validate karke duplicate email check karte hain aur password ko `bcrypt` se hash karke save karte hain.
Login mein `.select('+password')` se hash mangwa kar `bcrypt.compare` karte hain aur galat details par ek hi generic 401 error dete hain.
Verify hone ke baad access token aur `httpOnly` cookie mein refresh token bhejte hain.

### 168. [PR4. Explain the complete JWT authentication flow.](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR04%20-%20Explain%20the%20complete%20JWT%20authentication%20flow.md)
In my project, we use a two-token setup: a short-lived Access Token for 15 minutes and a Refresh Token for 7 days.
After login, the Access Token goes in the `Authorization: Bearer` header, while the Refresh Token stays safely in an `httpOnly` cookie and hashed in Redis or MongoDB.
When the Access Token expires, the frontend automatically calls `/auth/refresh` to get a fresh pair with token rotation.
On logout, we delete the stored refresh token from the server and clear the cookie.

**Hindi Recall:** Hum do tokens use karte hain: 15 minute ka Access Token header mein aur 7 din ka Refresh Token `httpOnly` cookie mein.
Jab Access Token expire hota hai, frontend silently `/auth/refresh` call karke naya token pair le leta hai.
Logout par server stored refresh token delete kar deta hai aur cookie clear kar deta hai.

### 169. [PR5. How do you implement Role-Based Authorization?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR05%20-%20How%20do%20you%20implement%20Role-Based%20Authorization.md)
In my project, we separate authentication from authorization using two middlewares: `protect` and `authorize`.
First, `protect` verifies the JWT token, loads the user's current role, and attaches it to `req.user`, returning `401` if not logged in.
Then `authorize(...roles)` checks if `req.user.role` is allowed for that route and returns `403` if not.
Inside services, we also check record ownership so normal users can only edit or cancel their own data.

**Hindi Recall:** Pehle `protect` middleware JWT verify karke `req.user` set karta hai, warna `401` error deta hai.
Phir `authorize('admin')` role check karta hai aur permission na hone par `403` deta hai.
Service layer mein ownership check bhi lagate hain taaki koi doosre user ka record change na kar sake.

### 170. [PR6. How do you handle errors in your project?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR06%20-%20How%20do%20you%20handle%20errors%20in%20your%20project.md)
In my project, we use centralized error handling instead of writing `try/catch` in every controller.
For expected failures like invalid input or missing records, our services throw a custom `AppError` with an HTTP status code.
An `asyncHandler` wrapper catches rejected promises and passes them to one global Express error middleware at the end.
That middleware logs the full error internally, maps known database or JWT errors, and sends a clean JSON message without leaking stack traces in production.

**Hindi Recall:** Project mein centralized error handling use hoti hai jahan har controller mein `try/catch` nahi likhna padta.
Expected errors ke liye service `AppError` throw karti hai aur `asyncHandler` use global `errorHandler` tak bhej deta hai.
Global middleware DB/JWT errors ko sahi status code mein badalta hai aur production mein stack trace hide rakhta hai.

### 171. [PR7. How do you manage database connections?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR07%20-%20How%20do%20you%20manage%20database%20connections.md)
In my project, we connect to MongoDB only once when the server starts, never inside API requests.
We keep the connection setup in a `config/db.js` file and tune Mongoose's connection pool with settings like `maxPoolSize`.
Our `server.js` waits for the database connection to succeed before calling `app.listen()`, so traffic never hits an unready server.
When the app receives a `SIGTERM` or `SIGINT` signal, we close the HTTP server and MongoDB connection gracefully.

**Hindi Recall:** Database connection sirf ek baar app start hote waqt banate hain aur Mongoose ka connection pool reuse karte hain.
DB connect hone ke baad hi server port par listen karta hai, aur fail hone par app turant exit ho jata hai.
Shutdown signal (`SIGTERM`) aane par pehle server aur phir DB connection ko cleanly close karte hain.

### 172. [PR8. How do you optimize slow APIs?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR08%20-%20How%20do%20you%20optimize%20slow%20APIs.md)
In my project, whenever an API is slow, we first measure where the time goes using request duration logs and MongoDB `.explain()`.
Most slow APIs come from missing indexes, returning huge payloads, or running N+1 queries inside loops.
We fix those by adding compound indexes, using `.select()`, `.lean()`, and pagination, and batching calls with `$in` or `Promise.all()`.
For frequent read endpoints, we cache results in Redis and move slow tasks like emails or PDFs to background queues.

**Hindi Recall:** Slow API ko sudharne ke liye pehle timing logs aur `.explain()` se asli bottleneck check karte hain.
Phir MongoDB compound indexes lagate hain, `.lean()`, `.select()` aur pagination se response chhota karte hain, aur N+1 loops hatate hain.
Baar-baar padhe jaane wale data par Redis cache lagate hain aur email/PDF jaise slow kaam background queue mein bhejte hain.

### 173. [PR9. How do you handle multiple concurrent requests?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR09%20-%20How%20do%20you%20handle%20multiple%20concurrent%20requests.md)
In my project, Node.js handles concurrent I/O requests through its non-blocking Event Loop, so we never run sync code like `readFileSync` in routes.
To use all CPU cores, we run multiple instances in PM2 cluster mode or Docker containers behind a load balancer, keeping state in Redis.
For database race conditions, like two users buying the last item together, we use atomic updates and MongoDB transactions instead of read-then-write checks.
We also use idempotency keys on payments and orders so double clicks or retries never create duplicate records.

**Hindi Recall:** Node ka Event Loop concurrent I/O sambhalta hai, isliye hum kabhi sync blocking code APIs mein nahi chalate.
Multi-core scaling ke liye PM2 cluster ya load balancer ke saath stateless server aur shared Redis use karte hain.
Race conditions aur double orders rokne ke liye atomic DB updates, transactions aur idempotency keys lagate hain.

### 174. [PR10. How do you secure your APIs?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR10%20-%20How%20do%20you%20secure%20your%20APIs.md)
In my project, we secure our APIs in layers starting with HTTPS, `helmet()` security headers, and strict CORS for our frontend domain.
We add Redis-backed rate limiting on auth routes and set a `10kb` JSON body limit to stop brute-force and large-payload attacks.
Every incoming request is validated with Zod and sanitized so attackers cannot inject query operators or extra fields like `role: 'admin'`.
We also hash passwords with `bcrypt`, use short-lived JWTs with `httpOnly` cookies, and verify record ownership inside services.

**Hindi Recall:** API security ke liye hum multi-layer protection lagate hain: `helmet()` headers, strict CORS, rate limiting aur `10kb` payload limit.
Zod validation aur sanitization se NoSQL injection aur extra fields (`role: 'admin'`) aane se rokte hain.
Passwords bcrypt se hash hote hain, refresh token `httpOnly` cookie mein rehta hai, aur har route par RBAC plus ownership check hota hai.

### 175. [PR11. How do you deploy your project?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR11%20-%20How%20do%20you%20deploy%20your%20project.md)
In my project, we containerize our Node.js app with Docker and automate testing and deployment using GitHub Actions.
Whenever we push to `main`, CI runs our lint and Jest tests, builds the Docker image, and deploys it to our cloud server.
In production, Nginx handles HTTPS and forwards traffic to our app, while secrets are injected through environment variables and validated at startup.
We also expose a `/health` check endpoint and handle `SIGTERM` graceful shutdowns so deployments do not drop active requests.

**Hindi Recall:** Code push hone par GitHub Actions pehle tests run karta hai, phir Docker image build karke cloud par deploy karta hai.
Production mein Nginx HTTPS sambhalta hai, secrets environment variables se aate hain aur startup par validate hote hain.
Zero-downtime deployment ke liye `/health` check aur `SIGTERM` graceful shutdown use karte hain.

### 176. [PR12. What was the most challenging issue you faced in your project?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR12%20-%20What%20was%20the%20most%20challenging%20issue%20you%20faced%20in%20your%20project.md)
In our e-commerce project, our toughest bug was inventory overselling during a flash sale when multiple users ordered the last item at the same time.
Our old code read the product stock first and saved the order in a separate step, so two concurrent requests both passed the check and drove stock negative.
I fixed it by replacing that logic with an atomic `findOneAndUpdate` check inside a MongoDB transaction, plus an idempotency key for duplicate clicks.
We verified the fix by firing 20 parallel requests for an item with 3 units left, and exactly 3 succeeded cleanly.

**Hindi Recall:** Mere project ka sabse bada challenge flash sale ke time concurrent checkout ki wajah se stock negative ho jana aur duplicate orders banna tha.
Purana code pehle stock read karta tha aur baad mein minus karta tha, jisse race condition ho rahi thi.
Isko maine MongoDB transaction mein atomic `findOneAndUpdate` aur idempotency key lagakar fix kiya aur 20 parallel requests se test kiya.

### 177. [PR13. How did you improve the performance of your project?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR13%20-%20How%20did%20you%20improve%20the%20performance%20of%20your%20project.md)
In my project, I improved backend performance across database queries, caching, and background jobs.
First, we checked slow endpoints with `.explain()` and added compound indexes, then switched list APIs to `.lean()`, `.select()`, and pagination.
Next, we removed N+1 loops using MongoDB aggregations and ran independent queries together with `Promise.all()`.
Finally, we added Redis caching for popular read endpoints and moved slow tasks like emails and PDF invoices into BullMQ background queues.

**Hindi Recall:** Performance improve karne ke liye humne `.explain()` check karke MongoDB compound indexes lagaye aur `.lean()`, `.select()` plus pagination use kiya.
N+1 loops hatakar aggregation aur `Promise.all()` lagaya, aur hot endpoints par Redis cache add kiya.
Email aur PDF generation jaise slow kaam BullMQ background queue mein daale taaki API response turant mile.

### 178. [PR14. How do you structure Controllers, Services and Models?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR14%20-%20How%20do%20you%20structure%20Controllers%2C%20Services%20and%20Models.md)
In my project, we keep a strict separation between Models, Services, and Controllers so every file stays small and easy to test.
Models only define the Mongoose schema, validation rules, and indexes.
Services hold all the business logic, calculations, and database calls, and they never touch `req` or `res`.
Controllers only extract inputs from `req`, call the right service function, and return the HTTP status and JSON response.

**Hindi Recall:** Controller sirf HTTP layer hai jo `req` se data lekar Service ko deta hai aur `res.json()` bhejta hai.
Saari business logic aur database operations Service mein rehte hain, jahan `req` aur `res` kabhi use nahi hote.
Model sirf database schema aur indexes sambhalta hai, jisse code clean, reusable aur test-friendly banta hai.

### 179. [PR15. How do you handle logs and production errors?](../Backend/Node/Answers/17%20-%20Project-Based%20Interview%20Questions/PR15%20-%20How%20do%20you%20handle%20logs%20and%20production%20errors.md)
In my project, we never use `console.log` in production; instead, we use Pino for fast structured JSON logging.
We attach a unique `requestId` to every incoming request so we can trace its full journey across logs, and we redact sensitive fields like passwords and tokens.
Expected 4xx errors are logged as warnings, while unexpected 5xx crashes are logged with full stack traces and sent to Sentry for instant alerts.
We also handle `unhandledRejection` and `uncaughtException` to log the crash and exit gracefully so PM2 or Docker restarts cleanly.

**Hindi Recall:** Production mein `console.log` ki jagah Pino se JSON format mein logs likhte hain aur password/token jaise fields redact karte hain.
Har request ko ek unique `requestId` milta hai taaki poora flow trace ho sake, aur 5xx errors Sentry par alert ke liye bheje jaate hain.
Client ko sirf safe message plus `requestId` dikhate hain, aur unexpected crash par app cleanly restart hota hai.

## 18 - Core JavaScript

### 180. [JS1. What is Closure in JavaScript?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS01%20-%20What%20is%20Closure%20in%20JavaScript.md)
A closure is created when an inner function remembers and can access variables from its outer function, even after the outer function has finished running.
Normally, local variables disappear when a function finishes, but closures keep those variables alive because the inner function still needs them.
We use closures to keep data private, build factory functions, and maintain state across function calls.

**Hindi Recall:** Closure tab banta hai jab ek inner function apne outer function ke variables ko yaad rakhta hai, chahe outer function execute hokar khatam bhi ho chuka ho.
Iska use private variables banane aur state maintain karne ke liye hota hai.

### 181. [JS2. What is Hoisting in JavaScript?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS02%20-%20What%20is%20Hoisting%20in%20JavaScript.md)
Hoisting is JavaScript's default behavior of moving variable and function declarations to the top of their scope before the code actually runs.
Because of this, you can call a regular function before you write it in your file.
However, `var` variables are hoisted with a value of `undefined`, while `let` and `const` are hoisted too but stay in a Temporal Dead Zone until their line is reached.

**Hindi Recall:** Hoisting ka matlab hai ki JavaScript code chalne se pehle variable aur function declarations ko scope ke top par le jaati hai.
`var` ki value `undefined` milti hai, jabki `let` aur `const` declare hone se pehle use karne par error dete hain.

### 182. [JS3. What is the difference between var, let, and const?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS03%20-%20Difference%20between%20var%2C%20let%20and%20const.md)
`var`, `let`, and `const` are used to declare variables in JavaScript, and they differ in scope, hoisting, and reassignment.
`var` is function-scoped and can be redeclared and reassigned, which often causes bugs.
`let` and `const` are block-scoped (inside `{}`), and `const` cannot be reassigned after it is given a value, making `const` the safest default choice.

**Hindi Recall:** `var` function-scoped hota hai aur redeclare bhi ho sakta hai, isliye aajkal avoid kiya jaata hai.
`let` aur `const` block-scoped hote hain; `let` ki value badal sakte hain par `const` ko reassign nahi kar sakte.

### 183. [JS4. What is the difference between == and ===?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS04%20-%20Difference%20between%20%3D%3D%20and%20%3D%3D%3D.md)
`==` is the loose equality operator that compares values after converting their data types if they are different.
`===` is the strict equality operator that compares both value and data type without doing any type conversion.
In modern JavaScript, we almost always use `===` because it avoids unexpected type-conversion bugs.

**Hindi Recall:** `==` sirf value check karta hai aur zaroorat padne par data type convert kar deta hai.
`===` value aur data type dono check karta hai bina kisi conversion ke, isliye coding mein `===` use karna best hai.

### 184. [JS5. What is the this keyword in JavaScript?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS05%20-%20What%20is%20the%20this%20keyword%20in%20JavaScript.md)
The `this` keyword refers to the object that is currently calling or executing a function.
Its value is not fixed—it changes depending on how a function is called.
When called as a method on an object, `this` points to that object; when called as a standalone function, it points to the global object (or `undefined` in strict mode).

**Hindi Recall:** `this` keyword us object ko refer karta hai jo abhi function ko call kar raha hai.
Iski value is baat par depend karti hai ki function kaise call hua hai, jabki arrow functions apna `this` bahar ke scope se lete hain.

### 185. [JS6. What is the difference between call, apply, and bind?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS06%20-%20Difference%20between%20call%2C%20apply%20and%20bind.md)
`call`, `apply`, and `bind` are methods used to manually set what `this` points to inside a function.
`call` and `apply` run the function right away—the only difference is that `call` takes arguments one by one, while `apply` takes them as an array.
`bind` does not run the function immediately; instead, it returns a new function with `this` permanently attached so you can call it later.

**Hindi Recall:** `call`, `apply`, aur `bind` teeno function ke andar `this` ki value set karne ke kaam aate hain.
`call` aur `apply` turant function chalate hain (bas arguments alag tarah se lete hain), jabki `bind` ek naya function return karta hai jise baad mein chala sakte hain.

### 186. [JS7. What is the difference between Shallow Copy and Deep Copy?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS07%20-%20Difference%20between%20Shallow%20Copy%20and%20Deep%20Copy.md)
A shallow copy creates a new object, but it only copies the top-level properties—any nested objects inside still share the same memory reference.
So if you change a nested property in the shallow copy, it also changes in the original object.
A deep copy creates a completely independent clone, including all nested objects, so changing one never affects the other.

**Hindi Recall:** Shallow copy sirf upar ki properties copy karta hai, andar ke nested objects wahi purana reference share karte hain.
Deep copy andar ke saare nested objects ko bhi naya banata hai, jisse ek mein change karne par doosre par asar nahi padta.

### 187. [JS8. What is the difference between map, filter, and reduce?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS08%20-%20Difference%20between%20map%2C%20filter%20and%20reduce.md)
`map`, `filter`, and `reduce` are array methods that transform or summarize arrays without changing the original array.
`map` transforms every item and returns a new array of the same length.
`filter` picks only the items that pass a condition, and `reduce` combines all items into a single value like a sum or an object.

**Hindi Recall:** `map` har element ko badal kar naya array deta hai, `filter` condition pass karne wale elements chhant kar naya array deta hai, aur `reduce` poore array ko jod kar ek single value bana deta hai.
Teeno original array ko change nahi karte.

### 188. [JS9. What is the difference between Debouncing and Throttling?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS09%20-%20Difference%20between%20Debouncing%20and%20Throttling.md)
Debouncing and throttling are techniques used to limit how often a function runs when an event fires rapidly, like typing or scrolling.
Debouncing waits until the user stops triggering the event for a set delay, and then runs the function once (great for search boxes).
Throttling runs the function at most once every fixed time interval, no matter how many times the event fires (great for scroll or resize events).

**Hindi Recall:** Debounce tab function chalata hai jab user kuch der ke liye ruk jaaye (jaise search box mein typing).
Throttle fix time interval par ek baar function chalata hai chahe event kitni bhi baar trigger ho (jaise scroll event).

### 189. [JS10. What is the difference between Regular Function and Arrow Function?](../Backend/Node/Answers/18%20-%20Core%20JavaScript/JS10%20-%20Difference%20between%20Regular%20Function%20and%20Arrow%20Function.md)
Arrow functions are a shorter syntax for writing functions, introduced in ES6, and they behave differently from regular functions around `this` and `arguments`.
A regular function gets its own `this` based on how it is called, while an arrow function has no `this` of its own and inherits it from the surrounding scope.
Also, regular functions can be used as constructors with `new` and are hoisted, whereas arrow functions cannot be used with `new`.

**Hindi Recall:** Arrow function likhne mein chhota hota hai aur iska apna `this` ya `arguments` object nahi hota—ye bahar ke scope se `this` leta hai.
Regular function ko `new` ke saath constructor ki tarah use kar sakte hain, par arrow function ko nahi.

## 19 - Output and Coding Practice

### 190. [OC1. Event Loop Output Questions](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC01%20-%20Event%20Loop%20Output%20Questions.md)
JavaScript executes synchronous code first on the call stack, then drains microtasks (`process.nextTick` and `Promise.then`), and finally runs macrotasks (`setTimeout`, `setImmediate`). When predicting output, trace top-to-bottom synchronous logs first, queue microtasks by priority, and queue timers last.

**Hindi Recall:** Sabse pehle synchronous code chalta hai, fir microtasks (`process.nextTick` aur `Promise.then`) execute hote hain, aur sabse last mein `setTimeout` jaise macrotasks chalte hain. Output batate waqt hamesha call stack -> microtask -> macrotask order follow karein.

### 191. [OC2. Closure and Loop Output (var vs let)](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC02%20-%20Closure%20and%20Loop%20Output%20(var%20vs%20let).md)
`var` is function-scoped, so a `for` loop with `var` shares a single variable across all iterations, causing `setTimeout` callbacks to print the final value. `let` is block-scoped, creating a fresh binding per iteration so each callback remembers its own value.

**Hindi Recall:** `var` function-scoped hota hai, isliye loop ke saare `setTimeout` callbacks ek hi `i` ko share karte hain aur final value `3` print hoti hai. `let` block-scoped hota hai, isliye har iteration mein naya variable banta hai aur `0, 1, 2` print hota hai.

### 192. [OC3. Remove Duplicates and Count Frequency in Array](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC03%20-%20Remove%20Duplicates%20and%20Count%20Frequency%20in%20Array.md)
To remove duplicates cleanly, pass the array to `new Set(arr)` and spread it back into an array, or use a `Set` manually for O(n) time. To count element frequencies, iterate once with a plain object or `Map`, incrementing each key's count.

**Hindi Recall:** Duplicates hatane ke liye `[...new Set(arr)]` sabse fast aur clean tareeka hai (O(n) time). Frequency count karne ke liye ek object ya `Map` bana kar array par ek loop chalate hain aur har element ka count `+1` karte hain.

### 193. [OC4. Reverse String and Palindrome Check](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC04%20-%20Reverse%20String%20and%20Palindrome%20Check.md)
For a quick solution, split the string into characters, reverse, and join, or use a two-pointer loop from both ends for O(1) extra space. For palindrome checks, normalize case and non-alphanumeric characters first, then compare pointers moving inward.

**Hindi Recall:** String reverse karne ke liye loop ya `split().reverse().join()` use kar sakte hain. Palindrome check karne ke liye string ko lowercase aur clean karke two-pointer (`left` aur `right`) se compare karna best hai kyunki isme extra space nahi lagta.

### 194. [OC5. Flatten a Nested Array](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC05%20-%20Flatten%20a%20Nested%20Array.md)
In modern JS, `arr.flat(Infinity)` flattens any depth in one call. In interviews when asked without `.flat()`, use recursion with `Array.isArray()` or an iterative stack to flatten nested arrays in O(n) time.

**Hindi Recall:** Built-in `arr.flat(Infinity)` se nested array ek line mein flatten ho jata hai. Manual approach mein `Array.isArray()` check karke recursion se har nested element ko result array mein push karte hain.

### 195. [OC6. Find Second Largest Number in Array](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC06%20-%20Find%20Second%20Largest%20Number%20in%20Array.md)
Track two variables—`first` and `second` initialized to `-Infinity`—in a single O(n) pass instead of sorting (which costs O(n log n)). Update `second` when a number is strictly between `second` and `first` so duplicates of the maximum are ignored.

**Hindi Recall:** Sorting ki jagah ek hi loop mein `first` aur `second` variable track karne se O(n) time mein answer mil jata hai. Duplicate max values ko ignore karne ke liye `num < first` condition lagana zaroori hai.

### 196. [OC7. Implement Simple Express CRUD API](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC07%20-%20Implement%20Simple%20Express%20CRUD%20API.md)
Create an Express app with `express.json()` middleware, an in-memory array as a store, and RESTful routes for `GET`, `POST`, `PUT`/`PATCH`, and `DELETE`. Always return proper HTTP status codes (`200`, `201`, `404`, `400`).

**Hindi Recall:** Express mein CRUD API banane ke liye `express.json()` middleware lagakar `GET`, `POST`, `PUT`, aur `DELETE` routes define karte hain. Har response mein sahi status code (`201`, `404`, `204`) bhejna aur `req.params.id` ko number mein convert karna dhyan rakhein.

### 197. [OC8. Write a Custom Auth Middleware in Express](../Backend/Node/Answers/19%20-%20Output%20and%20Coding%20Practice/OC08%20-%20Write%20a%20Custom%20Auth%20Middleware%20in%20Express.md)
An Express auth middleware reads the `Authorization: Bearer <token>` header, verifies the token (e.g., with `jsonwebtoken`), attaches the decoded user to `req.user`, and calls `next()`. If the header is missing or invalid, it immediately returns `401 Unauthorized` without calling `next()`.

**Hindi Recall:** Auth middleware `req.headers.authorization` se Bearer token nikaal kar `jwt.verify()` se check karta hai. Token sahi ho to `req.user` set karke `next()` call karte hain, warna `401` error return karke request wahin rok dete hain.

## 20 - SQL Basics

### 198. [SQL1. What is the difference between SQL and NoSQL?](../Backend/Node/Answers/20%20-%20SQL%20Basics/SQL01%20-%20Difference%20between%20SQL%20and%20NoSQL.md)
SQL databases store data in structured tables with fixed rows and columns, like an Excel sheet.
NoSQL databases store data in flexible formats like JSON documents, key-value pairs, or graphs without a strict schema.
SQL is great when relationships and data consistency matter, such as banking or order systems.
NoSQL is great when data changes often or you need to scale quickly across many servers.

**Hindi Recall:** SQL database mein data fixed tables (rows aur columns) mein store hota hai, jaise PostgreSQL ya MySQL.
NoSQL mein data flexible format (jaise JSON documents) mein hota hai, jaise MongoDB.
Jab data structure fixed ho aur relations strong chahiye toh SQL use karein, aur flexible/fast scaling ke liye NoSQL.

### 199. [SQL2. What are SQL Joins (INNER, LEFT, RIGHT)?](../Backend/Node/Answers/20%20-%20SQL%20Basics/SQL02%20-%20What%20are%20SQL%20Joins%20(INNER%2C%20LEFT%2C%20RIGHT).md)
SQL Joins let us combine rows from two or more tables using a matching column, usually an ID.
An `INNER JOIN` returns only the rows that have a match in both tables.
A `LEFT JOIN` returns all rows from the left table, plus matching rows from the right table (or `NULL` if there is no match).
A `RIGHT JOIN` does the opposite—it keeps all rows from the right table and matching rows from the left.

**Hindi Recall:** SQL Join do tables ke data ko ek common column (jaise `user_id`) ke base par jodta hai.
`INNER JOIN` sirf dono tables ke matching rows dikhata hai.
`LEFT JOIN` left table ki saari rows rakhta hai aur `RIGHT JOIN` right table ki saari rows rakhta hai.

### 200. [SQL3. What is Indexing in SQL?](../Backend/Node/Answers/20%20-%20SQL%20Basics/SQL03%20-%20What%20is%20Indexing%20in%20SQL.md)
An index in SQL is like the index page at the back of a book—it helps the database find rows without reading the whole table.
Without an index, SQL has to scan every single row one by one, which gets slow on large tables.
With an index on a column like `email`, lookups become much faster.
The trade-off is that indexes take extra disk space and slightly slow down `INSERT`, `UPDATE`, and `DELETE` operations.

**Hindi Recall:** SQL index bilkul book ke index jaisa hota hai jo database ko bina poori table padhe data dhundhne mein madad karta hai.
Isse `SELECT` queries bahut fast ho jaati hain, par writes (`INSERT`/`UPDATE`) thode slow aur storage thoda zyada lagta hai.
Isliye sirf unhi columns par index lagana chahiye jin par baar-baar search hota hai.

### 201. [SQL4. Difference between WHERE and HAVING?](../Backend/Node/Answers/20%20-%20SQL%20Basics/SQL04%20-%20Difference%20between%20WHERE%20and%20HAVING.md)
Both `WHERE` and `HAVING` filter data, but they run at different stages of a query.
`WHERE` filters individual rows *before* any grouping happens.
`HAVING` filters grouped results *after* `GROUP BY` and aggregate functions like `COUNT()` or `SUM()` run.
So you use `WHERE` for normal column conditions, and `HAVING` for conditions on aggregated totals.

**Hindi Recall:** `WHERE` aur `HAVING` dono data filter karte hain, par alag stage par kaam karte hain.
`WHERE` grouping se pehle individual rows ko filter karta hai, jabki `HAVING` `GROUP BY` ke baad aggregate values (`COUNT`, `SUM`) par lagta hai.
Pehle `WHERE` se rows kam karna query ko fast banata hai.

### 202. [SQL5. What is ACID in Databases?](../Backend/Node/Answers/20%20-%20SQL%20Basics/SQL05%20-%20What%20is%20ACID%20in%20Databases.md)
ACID is a set of four rules that keep database transactions safe and reliable, even if a server crashes halfway.
Atomicity means all steps in a transaction succeed together, or none of them happen at all.
Consistency ensures data always follows table rules, Isolation keeps concurrent transactions from messing each other up, and Durability means saved data stays saved.
For example, in a bank transfer, money should never leave one account without arriving in the other.

**Hindi Recall:** ACID chaar rules hain jo database transactions ko safe aur reliable banate hain: Atomicity, Consistency, Isolation, aur Durability.
Atomicity ka matlab hai ya toh poora transaction hoga ya bilkul nahi (all-or-nothing), jaise bank transfer.
Durability ensure karti hai ki ek baar `COMMIT` hone ke baad data crash ke baad bhi safe rahe.

### 203. [SQL6. What is Normalization?](../Backend/Node/Answers/20%20-%20SQL%20Basics/SQL06%20-%20What%20is%20Normalization.md)
Normalization is the process of organizing database tables to reduce duplicate data and avoid update mistakes.
Instead of repeating a customer's address in every order row, we keep customer details in a `users` table and link them by `user_id`.
If the customer changes their address, we only update one place instead of hundreds of rows.
The most common levels are 1NF (atomic values), 2NF (no partial dependencies), and 3NF (no transitive dependencies).

**Hindi Recall:** Normalization ka matlab hai database tables ko is tarah organize karna ki duplicate data na rahe aur data update karna aasaan ho.
Jaise har order mein user ka address repeat karne ke bajaye, `users` alag table mein rakhte hain aur `user_id` se link karte hain.
Normally apps mein 3NF (Third Normal Form) tak normalize kiya jaata hai.

## 21 - TypeScript Basics

### 204. [TS1. What is TypeScript and why use it with Node.js?](../Backend/Node/Answers/21%20-%20TypeScript%20Basics/TS01%20-%20What%20is%20TypeScript%20and%20why%20use%20it%20with%20Node.js.md)
TypeScript is a superset of JavaScript that adds static types—meaning you can define whether a variable is a string, number, or a specific object shape.
It checks your code for type mistakes *before* you run it, then compiles down to plain JavaScript for Node.js.
In a Node.js backend, this catches bugs like `undefined` properties or wrong API payloads early in your editor.
It also gives great autocomplete and makes large codebases much easier to refactor safely.

**Hindi Recall:** TypeScript JavaScript ka ek superset hai jo static types add karta hai aur run karne se pehle hi errors pakad leta hai.
Baad mein ye normal JavaScript mein compile ho jaata hai taaki Node.js ise chala sake.
Backend projects mein ye bugs kam karta hai aur autocomplete se coding fast aur safe banata hai.

### 205. [TS2. What is the difference between interface and type?](../Backend/Node/Answers/21%20-%20TypeScript%20Basics/TS02%20-%20Difference%20between%20interface%20and%20type.md)
Both `interface` and `type` let you describe the shape of objects and functions in TypeScript.
An `interface` is mainly built for object shapes and classes, and you can declare the same interface twice to merge its fields.
A `type` alias is more flexible—it can represent objects, unions (`string | number`), primitives, and tuples.
In practice, teams often use `interface` for object models and `type` for unions or utility combinations.

**Hindi Recall:** `interface` aur `type` dono data ka structure define karne ke kaam aate hain.
`interface` mainly objects ke liye hota hai aur declaration merging support karta hai, jabki `type` zyada flexible hai (unions, primitives sab bana sakta hai).
Aam taur par objects ke liye `interface` aur unions ya complex types ke liye `type` use karte hain.

### 206. [TS3. What is the difference between any and unknown?](../Backend/Node/Answers/21%20-%20TypeScript%20Basics/TS03%20-%20Difference%20between%20any%20and%20unknown.md)
Both `any` and `unknown` can hold any kind of value, like a string, number, or object.
`any` turns off TypeScript's type checking completely, so you can call any method on it without an error—which can crash at runtime.
`unknown` is the type-safe version: TypeScript forces you to check what the value actually is before you use it.
So you should always prefer `unknown` over `any` for external data like API responses or `JSON.parse()`.

**Hindi Recall:** `any` aur `unknown` dono mein kisi bhi type ki value aa sakti hai, par dono ka behaviour alag hai.
`any` type checking band kar deta hai, jisse runtime par crash ho sakta hai, jabki `unknown` use karne se pehle type check karna zaroori hota hai.
Isliye safe code ke liye hamesha `any` ki jagah `unknown` use karna chahiye.

### 207. [TS4. What are Generics in TypeScript?](../Backend/Node/Answers/21%20-%20TypeScript%20Basics/TS04%20-%20What%20are%20Generics%20in%20TypeScript.md)
Generics let you write reusable functions, classes, or types that work with many data types while keeping full type safety.
Instead of hardcoding `string` or `number`—or losing safety with `any`—you use a type placeholder like `<T>`.
When you call the function, TypeScript remembers the exact type you passed in and checks the return value.
They are super common in API wrappers, arrays (`Array<T>`), and `Promise<T>`.

**Hindi Recall:** Generics (`<T>`) humein aise reusable functions aur types banane dete hain jo alag-alag data types ke saath bina type safety khoye kaam karein.
Isse baar-baar ek hi logic alag types ke liye likhna nahi padta aur `any` use karne ki zaroorat bhi nahi padti.
Jaise `Promise<User>` ya `Array<string>` generics ke common examples hain.

### 208. [TS5. What are Union and Intersection Types?](../Backend/Node/Answers/21%20-%20TypeScript%20Basics/TS05%20-%20What%20are%20Union%20and%20Intersection%20Types.md)
A **Union type** (`|`) means a value can be *one of several* types—like `string | number`, similar to an "OR".
An **Intersection type** (`&`) combines multiple types into *one* type that must have all their properties, similar to an "AND".
Unions are great for flexible inputs or status strings like `'loading' | 'success' | 'error'`.
Intersections are great for merging objects, like adding timestamp fields to a user model.

**Hindi Recall:** Union type (`|`) ka matlab "OR" hota hai—matlab value diye gaye types mein se koi ek ho sakti hai (jaise `string | number`).
Intersection type (`&`) ka matlab "AND" hota hai—ye do ya zyada types ki saari properties ko ek mein jod deta hai.
Status options ke liye Union aur objects merge karne ke liye Intersection use hota hai.

### 209. [TS6. What are Utility Types (Partial, Pick, Omit)?](../Backend/Node/Answers/21%20-%20TypeScript%20Basics/TS06%20-%20What%20are%20Utility%20Types%20(Partial%2C%20Pick%2C%20Omit).md)
Utility types are built-in TypeScript helpers that transform an existing type into a new one so you do not have to rewrite it.
`Partial<T>` makes every property optional, which is great for `PATCH` update payloads.
`Pick<T, Keys>` creates a smaller type with only the fields you choose, like taking just `id` and `name` from a `User`.
`Omit<T, Keys>` does the opposite—it keeps everything *except* the fields you exclude, like hiding `password` in an API response.

**Hindi Recall:** Utility types TypeScript ke built-in helpers hain jo purane types se naye types banate hain.
`Partial<T>` sabhi fields ko optional bana deta hai (update APIs ke liye best).
`Pick` sirf chune hue fields rakhta hai, aur `Omit` bataye gaye fields (jaise `password`) ko hata deta hai.

