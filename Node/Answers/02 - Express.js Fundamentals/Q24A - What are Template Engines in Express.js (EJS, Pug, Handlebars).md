# Q24A. What are Template Engines in Express.js (EJS, Pug, Handlebars)?

**Interview Answer (Simple):**
A **Template Engine** lets Express.js generate **dynamic HTML pages on the server (SSR)** by combining static HTML templates with runtime data (like a user's name, order list, or invoice). You configure it with `app.set("view engine", "ejs")` and send rendered HTML using `res.render("profile", { user })`. Popular engines are **EJS** (looks like standard HTML with `<%= %>`), **Handlebars** (`{{ }}`, logic-less), and **Pug** (indentation-based, concise). While modern SPAs use React/Next.js + JSON APIs, template engines are still widely used for **transactional emails, PDF invoices, admin panels, and SEO pages**.

**Key Points:**
- **Server-Side Rendering (SSR):** Browser receives ready-to-display HTML instead of an empty `<div id="root"></div>`.
- **Popular Engines:**
  - **EJS:** Closest to plain HTML (`<%= user.name %>`, `<% for (...) { %>`).
  - **Handlebars (hbs):** Clean `{{variable}}` syntax, enforces minimal logic in views.
  - **Pug (formerly Jade):** Indentation-based, no closing tags.
- **Security (XSS):** Always use escaped output (`<%= val %>` in EJS, `{{val}}` in Handlebars), never unescaped (`<%- val %>` / `{{{val}}}`) on user input.

**Example:**
```js
app.set("view engine", "ejs");

app.get("/invoice/:id", async (req, res) => {
  const order = await getOrder(req.params.id);
  res.render("invoice", { order }); // renders views/invoice.ejs
});
```

**Hindi Summary:**
Template Engine Express server par hi HTML ke andar dynamic data bhar ke **Server-Side Rendered (SSR)** page banata hai (`app.set("view engine", "ejs")` + `res.render()`). Aajkal React/Next.js ke alawa **Email templates aur PDF invoices** ke liye EJS/Handlebars bahut use hote hain.
