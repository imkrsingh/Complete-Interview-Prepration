# RP11. What is Axios and Interceptors in React?

**Interview Answer (Simple):**
- **Axios:** Axios is a JS library used to make HTTP requests (`GET`, `POST`, `PUT`, `DELETE`) and get data from a server.
  - **Why do we use Axios?** Easier to use than `fetch`, automatically handles JSON data, and supports **request and response interceptors**.
- **Interceptor (feature of Axios):** An **Interceptor** allows us to intercept and modify HTTP requests and responses globally—essentially **middleware for API calls**.
  - **Why do we use Interceptors?**
    1. Add `Authorization` tokens automatically to every request
    2. Global error handling (`401`, `403`, `500`) and auto-refreshing expired tokens

**Example:**
```js
import axios from "axios";

const api = axios.create({ baseURL: "/api" });

// Request Interceptor: attach token automatically
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("accessToken");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Response Interceptor: global 401/500 handling
api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.response?.status === 401) window.location.href = "/login";
    return Promise.reject(err);
  }
);
```

**Hindi Summary:**
Axios ek HTTP client library hai jo `fetch` se easy hai, automatic JSON parse karti hai, aur **Interceptors** deti hai. Interceptors API calls ka middleware hai—har request mein token lagane aur globally `401`/`500` errors handle karne ke kaam aata hai.
