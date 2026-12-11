# T3. What is Jest?

**Interview Answer (Simple):**
Jest is a popular all-in-one JavaScript testing framework used for Node.js and frontend apps. Instead of installing separate tools for running tests, making assertions, and mocking functions, Jest gives you everything in one package. It lets you organize tests with `describe` and `test`, check outputs with `expect`, mock modules with `jest.mock`, and generate coverage reports. It also supports `async/await` cleanly, which makes testing backend code simple.

**Key Points:**
- All-in-one package: test runner, `expect()` assertions, mocking (`jest.fn`, `jest.mock`), and coverage.
- Supports `async/await` cleanly along with `.resolves` and `.rejects`.
- Provides setup/cleanup hooks like `beforeAll`, `beforeEach`, `afterEach`, and `afterAll`.
- Use `toBe()` for primitives (`===`) and `toEqual()` for comparing objects or arrays.
- Use `--runInBand` for database tests so test files run sequentially without conflicts.

**Example:**
```js
jest.mock('../services/payment');
test('returns paid status on checkout', async () => {
  payment.charge.mockResolvedValue({ id: 'rcpt_1' });
  const res = await checkout('u1', 500);
  expect(res).toEqual({ status: 'paid', receiptId: 'rcpt_1' });
});
```

**Hindi Summary:**
Jest ek complete JavaScript testing framework hai jo test runner, `expect` assertions, mocking aur coverage sab ek saath deta hai.
Backend mein async/await functions aur Supertest ke saath ye sabse zyada use hota hai.
Database tests ke liye `jest --runInBand` use karte hain taaki tests ek ke baad ek chalein aur clash na hon.
