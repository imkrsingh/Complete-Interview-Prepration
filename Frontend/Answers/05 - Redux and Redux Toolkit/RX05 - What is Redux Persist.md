# RX05. What is Redux Persist?

**Interview Answer (Simple):**
**Redux Persist** is a library that saves Redux state to storage (like browser `localStorage`) and restores it automatically when the app reloads.

**Key Points:**
- **Problem Solved:** Normal Redux state resets to initial values when the user refreshes the page.
- **How it works:** Automatically syncs selected Redux slices to `localStorage` / `sessionStorage` and rehydrates the store on reload.
- **Common Use Cases:** Keeping auth state, user preferences, or shopping cart items intact across page refreshes.

**Example:**
```js
import { persistReducer, persistStore } from "redux-persist";
import storage from "redux-persist/lib/storage"; // localStorage

const persistConfig = { key: "root", storage };
const persistedReducer = persistReducer(persistConfig, rootReducer);
```

**Hindi Summary:**
**Redux Persist** ek library hai jo Redux ki state ko browser storage (jaise `localStorage`) mein save kar deti hai aur page reload hone par automatically wapas restore kar deti hai.
