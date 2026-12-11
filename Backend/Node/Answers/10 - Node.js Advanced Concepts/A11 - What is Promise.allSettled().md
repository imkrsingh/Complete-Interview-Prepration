# A11. What is Promise.allSettled()?

**Interview Answer (Simple):**
`Promise.allSettled()` runs multiple Promises in parallel and waits until every single one finishes, whether it succeeds or fails.
Unlike `Promise.all()`, it never rejects—even if some or all tasks fail.
Instead, it gives you an array of result objects showing `{ status: 'fulfilled', value }` for successes and `{ status: 'rejected', reason }` for failures.
It's ideal for batch tasks like sending bulk emails or calling multiple APIs where partial success is okay and you want a report of what failed.

**Key Points:**
- Waits for every Promise to finish (fulfilled or rejected) and never rejects.
- Each item in the result array has `status: 'fulfilled'` (with `value`) or `'rejected'` (with `reason`).
- Preserves partial results instead of throwing everything away when one task fails.
- Best for bulk notifications, multi-file uploads, or calling independent third-party services.

**Example:**
```js
const results = await Promise.allSettled([sendEmail(u1), sendEmail(u2)]);
// [
//   { status: 'fulfilled', value: 'sent' },
//   { status: 'rejected', reason: Error('SMTP timeout') }
// ]
```

**Hindi Summary:**
`Promise.allSettled()` saare Promises ke khatam hone ka wait karta hai — chahe pass hon ya fail — aur kabhi reject nahi hota.
Ye har task ka `{ status, value/reason }` object return karta hai taaki aap pass aur fail alag kar sakein.
Bulk emails, file uploads ya multi-API calls mein best hai jahan ek fail hone par baaki kaam rukna nahi chahiye.
