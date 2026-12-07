# Q14. What is the next() function in Express.js?

**Interview Answer (Simple):**
In Express, `next()` is a function inside middleware that tells Express, "I am finished here, move on to the next middleware or route handler."
If a middleware does not send a response back and forgets to call `next()`, the user's request hangs and eventually times out.
You can also pass an error into it like `next(err)` to jump straight to your error-handling middleware.

**Key Points:**
- `next()` passes control to the next matching middleware or route handler.
- `next(err)` skips normal routes and goes directly to the central `(err, req, res, next)` handler.
- `next('route')` skips remaining callbacks on the current route and moves to the next route.
- Never call `next()` after sending a response, or Express throws a "headers already sent" error.

**Example:**
```js
app.get('/user/:id', async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);
    res.json(user);
  } catch (err) {
    next(err); // jumps to central error middleware
  }
});
```

**Hindi Summary:**
`next()` Express ko batata hai ki current middleware ka kaam ho gaya, ab agle middleware ya route par jao.
Error aane par `next(err)` seedha error handler par le jata hai, aur response bhejne ke baad `next()` kabhi call nahi karna chahiye.
