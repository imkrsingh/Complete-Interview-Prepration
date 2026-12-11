# JS23. Browser Storage (Local Storage, Session Storage, Cookies) and Reflow vs Repaint

**Interview Answer (Simple):**
- **Local Storage:** Stores data in browser permanently; does not expire even after browser close. Limit: **~5–10 MB**, stored as key-value (string). **Used for:** Theme setting, user preferences.
- **Session Storage:** Stores data for one browser tab/session; deleted when the tab is closed. Limit: **~5 MB**. **Used for:** Temporary form data.
- **Cookies:** Stores small data sent with every HTTP request; can have an expiry time. Limit: **~4 KB**. **Used for:** Authentication, session management, tracking.

**Reflow vs Repaint:**
- **Reflow (Layout):** Happens when element size/position changes (`width`, `top`, `font-size`)—expensive!
- **Repaint:** Visual style change (`color`, `background`) without changing layout. Animate `transform` and `opacity` for 60fps.

**Example:**
```js
localStorage.setItem("theme", "dark");
sessionStorage.setItem("draftForm", JSON.stringify({ step: 2 }));
```

**Hindi Summary:**
**Local Storage** (~5–10MB) permanently save karta hai (theme/preferences), **Session Storage** (~5MB) tab close hone par delete hota hai (temp form), aur **Cookies** (~4KB) har HTTP request ke saath jaati hain (Auth/Session ke liye).
