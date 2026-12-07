# FS02. Access Token expired mid-request - silent refresh without logging out user

**Interview Answer (Simple):**
When an access token expires, the API returns a `401 Unauthorized` error. Instead of logging the user out, we use an Axios response interceptor to catch that `401`, call `/auth/refresh` using the HttpOnly refresh token, and retry the original failed request with the new token. If multiple requests fail at the same time, we queue them so the refresh API is only called once.

**Key Points:**
- Keep access tokens short-lived (e.g. 15 mins) and refresh tokens long-lived (e.g. 7 days).
- Use a `isRefreshing` flag and a promise queue so parallel 401s don't trigger multiple refresh calls.
- Mark the retried request with `_retry = true` to avoid an infinite loop if refresh also fails.
- If the refresh token is expired or invalid, clear state and redirect to login.

**Example:**
```js
api.interceptors.response.use(res => res, async err => {
  const orig = err.config;
  if (err.response?.status === 401 && !orig._retry) {
    orig._retry = true;
    await api.post('/auth/refresh'); // sets new cookie/token
    return api(orig);
  }
  return Promise.reject(err);
});
```

**Hindi Summary:**
Agar request ke beech access token expire ho jaye, toh Axios interceptor `401` pakad kar silently `/auth/refresh` call karta hai.
Naya token milne ke baad failed request automatically retry ho jati hai aur user logout nahi hota.
