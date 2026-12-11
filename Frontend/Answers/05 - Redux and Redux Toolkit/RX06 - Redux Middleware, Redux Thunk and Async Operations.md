# RX06. Redux Middleware, Redux Thunk and Async Operations

**Interview Answer (Simple):**
- **How Redux handles async operations:** Redux handles async operations using middleware like `redux-thunk`.
- **What is Redux Thunk?** Redux Thunk is a middleware that allows us to write asynchronous logic (like API calls) in Redux. (`Thunk = middleman between API and Store`). Without Thunk, Redux can only handle synchronous actions.
- **What is Middleware in Redux?** Middleware is a bridge between action and reducer that allows extra logic like async calls, logging, or validations. (Example: **Redux Thunk** -> handle async actions).

**Key Points:**
- **Why use Redux Thunk:** Without Thunk, Redux only dispatches plain synchronous action objects.
- **Middleware Flow:** `UI -> dispatch -> Middleware (Thunk/Logger) -> Reducer -> Store`.
- **In RTK:** `redux-thunk` is built in, and `createAsyncThunk` is used for async API calls.

**Example:**
```js
import { createAsyncThunk } from "@reduxjs/toolkit";

export const fetchUsers = createAsyncThunk("users/fetch", async () => {
  const res = await fetch("/api/users");
  return res.json();
});
```

**Hindi Summary:**
Redux mein async operations (jaise API calls) handle karne ke liye middleware use hota hai, jaise **Redux Thunk** (`Thunk = API aur Store ke beech middleman`). Bina Thunk ke Redux sirf synchronous actions handle kar sakta hai. Middleware action aur reducer ke beech ek bridge hota hai jo async calls, logging ya validation handle karta hai.
