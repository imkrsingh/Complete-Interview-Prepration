# T2. What is Integration Testing?

**Interview Answer (Simple):**
Integration testing checks how multiple parts of your application work together as a complete flow. In Node.js, this usually means sending an HTTP request through an Express route, middleware, and controller, and reading or saving to a real test database. It catches bugs that unit tests miss, like wrong middleware order, broken MongoDB queries, or wrong HTTP status codes. We always run integration tests against an isolated test database, never production.

**Key Points:**
- Tests multiple layers together: route -> middleware -> controller -> test database.
- Catches wiring bugs like broken DB queries, auth middleware issues, and wrong status codes.
- Uses an isolated test database (like `mongodb-memory-server` or Docker) and cleans up between tests.
- Still mocks paid third-party APIs like Stripe or email providers.
- Slower than unit tests, so we focus integration tests on important API flows.

**Example:**
```js
test('POST /api/users saves user and returns 201', async () => {
  const res = await request(app).post('/api/users').send({ name: 'Amit', email: 'a@test.com' });
  expect(res.status).toBe(201);
  const saved = await User.findOne({ email: 'a@test.com' });
  expect(saved).not.toBeNull();
});
```

**Hindi Summary:**
Integration testing mein app ke multiple parts (route, middleware, controller aur real test database) ko ek saath test karte hain.
Ye un bugs ko pakadta hai jo unit tests chhod dete hain, jaise galat DB query, middleware order ya galat status code.
Iske liye hamesha alag test database use karte hain aur har test ke baad data clean karte hain.
