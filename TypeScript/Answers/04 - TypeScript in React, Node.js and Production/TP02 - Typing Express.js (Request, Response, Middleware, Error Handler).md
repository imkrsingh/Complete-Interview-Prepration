# TP02. Typing Express.js (Request, Response, Middleware, Error Handler)

**Interview Answer (Simple):**
In Express.js with TypeScript, import `Request`, `Response`, `NextFunction`, and `ErrorRequestHandler` from `"express"`. You can type route params, query, and body directly via `Request<Params, ResBody, ReqBody, Query>`, or keep it clean by validating `req.body` with **Zod** inside middleware. For custom properties like `req.user` set by JWT auth middleware, use **Module Augmentation** on `express-serve-static-core`.

**Key Points:**
- **Async Error Handling:** In Express 4, wrap async handlers or use `express-async-errors`; Express 5 handles rejected promises natively.
- **Error Middleware:** Must have all 4 parameters `(err: Error, req: Request, res: Response, next: NextFunction)` typed as `ErrorRequestHandler`.
- **`req.user` Typing:** Augment `Express.Request` in `types/express.d.ts` so every route gets full autocomplete on `req.user`.

**Example:**
```ts
import type { Request, Response, ErrorRequestHandler } from "express";

app.post("/users", (req: Request<{}, {}, { name: string }>, res: Response) => {
  res.status(201).json({ name: req.body.name });
});

export const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  res.status(500).json({ error: err.message });
};
```

**Hindi Summary:**
Express mein `Request`, `Response`, `NextFunction` aur `ErrorRequestHandler` import karte hain. `req.user` jaisi auth properties ke liye Module Augmentation use karte hain, aur `req.body` validation ke liye Zod best hai.
