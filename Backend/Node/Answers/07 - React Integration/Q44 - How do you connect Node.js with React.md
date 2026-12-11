# Q44. How do you connect Node.js with React?

**Interview Answer (Simple):**
React and Node.js are two separate apps—React runs in the browser and Node runs on the server. They talk to each other over HTTP APIs using `fetch` or `axios`, sending and receiving JSON data. Because they run on different ports during development, we enable `cors` on the Express server or set up a dev proxy. React never connects to the database directly; every request goes through the Node API.

**Key Points:**
- **API calls:** React uses `fetch` or `axios` to call Express routes like `/api/users`.
- **CORS:** Enable `cors()` in Express so the browser allows requests from React's origin.
- **Dev proxy / Env URL:** Keep the API URL in `.env` (`VITE_API_URL`) or use a Vite/CRA proxy.
- **Production:** Deploy separately, or serve React's `dist/` build from Express (Express 4 uses `*`, Express 5 uses `/{*splat}` for catch-all routes).

**Example:**
```js
// Express API
app.use(cors({ origin: 'http://localhost:5173' }));
app.get('/api/users', (req, res) => res.json([{ name: 'Amit' }]));

// React component
useEffect(() => {
  fetch('http://localhost:5000/api/users').then(r => r.json()).then(setUsers);
}, []);
```

**Hindi Summary:**
React frontend browser mein chalta hai aur Node backend server par—dono `fetch` ya `axios` ke through HTTP JSON API se baat karte hain.
Development mein alag-alag ports ki wajah se Express mein `cors()` lagana zaroori hota hai.
React kabhi seedha database se connect nahi hota, saara data Node API ke through aata hai.
