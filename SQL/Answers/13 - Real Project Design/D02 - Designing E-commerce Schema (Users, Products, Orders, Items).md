# D2. Designing E-commerce Schema (Users, Products, Orders, Items)

**Interview Answer (Simple):**
An e-commerce schema connects `users`, `products`, `orders`, and `order_items`. Because an order can have many products and a product can be in many orders, `order_items` acts as the join table. Importantly, we copy `unit_price` into `order_items` at purchase time so future product price changes never alter past order totals.

**Key Points:**
- Use `NUMERIC(10, 2)` or integer `cents` for money, never `FLOAT` (avoids rounding bugs).
- Store `unit_price` in `order_items` as a snapshot of the price when ordered.
- Use `CHECK (stock >= 0)` on `products` and update stock inside a transaction.
- Index `orders(user_id)` and `order_items(order_id)` for fast order history queries.

**Example:**
```sql
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT REFERENCES users(id),
  total_amount NUMERIC(10, 2) NOT NULL
);
CREATE TABLE order_items (
  order_id BIGINT REFERENCES orders(id) ON DELETE CASCADE,
  product_id BIGINT REFERENCES products(id),
  quantity INT NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(10, 2) NOT NULL
);
```

**Hindi Summary:**
E-commerce mein `users`, `products`, `orders` aur `order_items` tables hoti hain. `order_items` mein kharidne ke time ka `unit_price` save karte hain taaki baad mein product ka price badalne par purane orders ka bill na bigde.
