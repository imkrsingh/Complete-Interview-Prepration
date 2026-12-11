# E1. What is express.Router()?

**Interview Answer (Simple):**
`express.Router()` creates a mini Express app that holds its own routes and middleware.
Instead of putting every route inside one huge `app.js` file, we split routes by feature like users or products into separate files.
Then we attach each router to the main app using `app.use()`.
This keeps our code clean, modular, and easy to maintain.

**Key Points:**
- Creates an isolated, modular router object for a group of routes.
- Keeps `app.js` clean in medium and large projects.
- Supports router-level middleware (like auth) only for its own routes.
- Mounted on the main app with `app.use('/api/users', userRouter)`.

**Example:**
```js
const router = express.Router();
router.use(authMiddleware);
router.get('/', getUsers);
router.post('/', createUser);
app.use('/api/users', router);
```

**Hindi Summary:**
`express.Router()` ek mini Express app jaisa hota hai jisme apne alag routes aur middleware hote hain.
Bade project mein saare routes `app.js` mein likhne ke bajaye hum feature-wise files banate hain aur `app.use()` se mount karte hain.
Isse code clean rehta hai aur middleware sirf usi router ke routes par lagta hai.
