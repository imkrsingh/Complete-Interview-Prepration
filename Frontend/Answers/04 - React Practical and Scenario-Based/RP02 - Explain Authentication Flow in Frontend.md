# RP02. Explain Authentication Flow in Frontend?

**Interview Answer (Simple):**
In a typical frontend authentication flow:
1. User logs in (submits credentials).
2. Server sends a JWT token.
3. Token is stored in `localStorage` or cookies (`HttpOnly` cookies are safest against XSS).
4. Token is sent in the `Authorization` header (`Bearer <token>`) with API requests.
5. Protected routes check the token before allowing access (redirecting unauthenticated users to login).

**Key Points:**
- **Login:** Send credentials via `POST`, receive JWT token.
- **Storage:** Store in `localStorage` or `HttpOnly` cookies.
- **Header:** Attach token in `Authorization: Bearer <token>` on every protected API call (e.g., via Axios Interceptor).
- **Protected Routes:** Verify token/auth state before rendering private pages.

**Example:**
```jsx
function ProtectedRoute({ children }) {
  const token = localStorage.getItem("token");
  return token ? children : <Navigate to="/login" replace />;
}
```

**Hindi Summary:**
Frontend authentication flow mein user login karta hai -> server JWT token bhejta hai -> frontend token ko `localStorage` ya cookies mein store karta hai -> har API request ke `Authorization` header mein token bhejta hai -> aur protected routes token check karke access dete hain.
