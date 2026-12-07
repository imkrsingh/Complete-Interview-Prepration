# SS02. Design a Payment System and Double-Entry Ledger (Idempotency, Outbox)

**Interview Answer (Simple):**
A Payment System (like Stripe/Paytm) requires **100% accuracy** and **zero duplicate charges**.
1. **Idempotency:** Every `/pay` request carries a client-generated `idempotencyKey`. The server stores `(idempotencyKey -> response)` in Redis/PostgreSQL so network retries return the same result without charging twice.
2. **Double-Entry Ledger:** Never just `UPDATE balance = balance - 100`. Store an **append-only ledger** with two balanced rows for every transaction (`DEBIT` user wallet `-100`, `CREDIT` merchant `+100`) inside one ACID PostgreSQL transaction (`SERIALIZABLE` or `SELECT ... FOR UPDATE` in sorted account-ID order to avoid deadlocks).
3. **Outbox + Reconciliation:** Use the **Transactional Outbox** pattern to publish payment events reliably, and run nightly **Reconciliation** jobs against bank/PSP settlement files.

**Key Points:**
- **Prevent Deadlocks:** Always lock accounts in sorted order (`min(fromId, toId)` first) during transfers.
- **Webhooks:** Payment gateways (Stripe/Razorpay) send async webhooks—verify HMAC signatures and process idempotently.
- **Immutable Ledger:** Never `DELETE` or `UPDATE` ledger entries; reverse mistakes with a new compensating entry.

**Example:**
```text
Transaction #TX101 (ACID):
  Row 1: Account=User_A   | DEBIT  | -500
  Row 2: Account=Merchant | CREDIT | +500
Sum of all ledger rows = 0 (always balanced!)
```

**Hindi Summary:**
Payment System mein double charge rokne ke liye **Idempotency Key** lagate hain. Balance update karne ke bajay append-only **Double-Entry Ledger** (`DEBIT` + `CREDIT`) ACID transaction mein likhte hain, aur webhooks/reconciliation se consistency verify karte hain.
