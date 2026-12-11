# PR14. How do you structure Controllers, Services and Models?

**Interview Answer (Simple):**
In my project, we keep a strict separation between Models, Services, and Controllers so every file stays small and easy to test.
Models only define the Mongoose schema, validation rules, and indexes.
Services hold all the business logic, calculations, and database calls, and they never touch `req` or `res`.
Controllers only extract inputs from `req`, call the right service function, and return the HTTP status and JSON response.

**Key Points:**
- **Controller (HTTP Only):** Reads `req.body/params`, calls the service, and returns `res.json()`.
- **Service (Business Logic):** Runs rules, transactions, and queries; throws `AppError` on failure.
- **Model (Data Layer):** Defines schemas, validation rules, indexes, and hooks (never HTTP logic).
- **Why It Works:** Services are reusable in cron jobs or queues and super easy to unit-test.

**Example:**
```js
exports.createOrder = asyncHandler(async (req, res) => {
  const order = await orderService.createOrder(req.user.id, req.body.items);
  res.status(201).json({ success: true, data: order });
});
```

**Hindi Summary:**
Controller sirf HTTP layer hai jo `req` se data lekar Service ko deta hai aur `res.json()` bhejta hai.
Saari business logic aur database operations Service mein rehte hain, jahan `req` aur `res` kabhi use nahi hote.
Model sirf database schema aur indexes sambhalta hai, jisse code clean, reusable aur test-friendly banta hai.
