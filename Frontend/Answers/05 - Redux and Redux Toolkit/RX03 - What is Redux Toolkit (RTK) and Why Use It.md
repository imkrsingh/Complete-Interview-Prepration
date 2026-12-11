# RX03. What is Redux Toolkit (RTK) and Why Use It?

**Interview Answer (Simple):**
**Redux Toolkit (RTK)** is the modern standard way to use Redux that helps you write simpler, cleaner, and less repetitive Redux code.

**Why use Redux Toolkit (RTK)?**
- Reduces boilerplate code
- Easier and cleaner Redux setup (`configureStore`)
- Combines actions & reducers (`createSlice`)
- Built-in support for async API calls (`createAsyncThunk` & RTK Query)

**Example:**
```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; }, // Immer handles immutability
  },
});

export const { increment } = counterSlice.actions;
export default counterSlice.reducer;
```

**Hindi Summary:**
Redux Toolkit (RTK) Redux likhne ka modern standard tarika hai—yeh boilerplate code kam karta hai, `createSlice` mein actions aur reducers ek saath deta hai, aur async API calls ke liye built-in support deta hai.
