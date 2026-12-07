# SS03. Design Ticketmaster or BookMyShow (Seat Locking & Concurrency)

**Interview Answer (Simple):**
In **BookMyShow / Ticketmaster**, thousands of users click the exact same seat (`A12`) during a concert/movie launch.
1. **Read Path:** Seat map availability is cached in Redis/CDN with short TTL or pushed via WebSockets/SSE.
2. **Temporary Seat Lock (10 min):** When User 1 selects `A12` and clicks Checkout, we acquire a **Redis Distributed Lock** (`SET seat:show1:A12 user1 NX EX 600`) AND mark the seat `RESERVED` in PostgreSQL with `reserved_until = NOW() + 10 min`.
3. **Payment & Expiry:** If User 1 pays within 10 minutes, confirm booking (`BOOKED`). If the timer expires or payment fails, the Redis TTL expires automatically and the seat becomes `AVAILABLE` again.

**Key Points:**
- **DB-Level Safety Net:** Even if Redis fails, PostgreSQL `UPDATE seats SET status='BOOKED' WHERE id=$1 AND status='RESERVED' AND locked_by=$2` guarantees only one user books the seat.
- **Waiting Room:** For mega-concerts, use a virtual queue before users even hit the seat-map DB.

**Example:**
```text
User 1 clicks Seat A12 -> SET seat:show1:A12 "u1" NX EX 600 -> OK (Locked 10 min)
User 2 clicks Seat A12 -> SET ... NX fails -> "Seat temporarily held by another user"
```

**Hindi Summary:**
BookMyShow mein ek seat do logon ko na mile iske liye **Redis Distributed Lock (`SET NX EX 600`)** se 10 minute ka temporary hold lagate hain, aur payment complete hone par PostgreSQL mein atomic update se seat `BOOKED` karte hain.
