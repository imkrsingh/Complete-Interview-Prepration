# RP07. What are HTML Entities?

**Interview Answer (Simple):**
HTML entities are special character sequences starting with `&` and ending with `;` used to display reserved HTML characters (like `<`, `>`, `&`) or special symbols (like `©`, `₹`, non-breaking space) without the browser interpreting them as HTML tags. They are also essential for security: escaping user input into HTML entities prevents Cross-Site Scripting (XSS) attacks.

**Key Points:**
- Reserved characters like `<` (`&lt;`), `>` (`&gt;`), `&` (`&amp;`), and `"` (`&quot;`) must be escaped to render as plain text.
- Useful for symbols not easily typed on a keyboard, such as `&copy;` (`©`), `&reg;` (`®`), and `&nbsp;` (non-breaking space).
- React automatically escapes strings inside JSX `{...}` into safe text, protecting against XSS by default.

**Example:**
```html
<!-- Renders literal <div> instead of creating a div element -->
<p>Use &lt;div&gt; to create a container. &copy; 2026</p>
```

**Hindi Summary:**
HTML entities special codes hote hain jo `&` se shuru aur `;` par khatam hote hain, jaise `&lt;` ya `&copy;`. Inka use reserved HTML characters (`<`, `>`, `&`) ko normal text ki tarah dikhane aur special symbols print karne ke liye hota hai. Yeh XSS attacks se bachne ke liye user input ko escape karne mein bhi kaam aate hain.
