# BS02. Prevent Double Payment or Duplicate Order on Double Click

**Interview Answer (Simple):**
On the frontend, I disable the Pay button immediately after the first click and show a loading spinner. On the backend, I use an Idempotency Key generated per checkout attempt and send it in the request header. Before charging the card or creating an order, the server checks Redis or the database to see if that key was already processed. If it was, I return the saved response instead of creating a second payment.

**Key Points:**
- Disable the submit button on the UI after the first click.
- Require a unique `Idempotency-Key` header for payment/order APIs.
- Store the key in Redis or a DB unique column with the response.
- Return the previous result if the same key arrives again.

**Example:**
```js
app.post("/pay", async (req, res) => {
  const key = req.headers["idempotency-key"];
  const cached = await redis.get(`idem:${key}`);
  if (cached) return res.json(JSON.parse(cached));
  const result = await processPayment(req.body);
  await redis.set(`idem:${key}`, JSON.stringify(result), "EX", 3600);
  res.json(result);
});
```

**Hindi Summary:**
Frontend pe click ke turant baad button disable karte hain, aur backend pe `Idempotency-Key` use karte hain.
Agar same key dobara aaye toh naya payment nahi karte, bas pehle wala result wapas bhej dete hain.
