# CS04. Difference between `display: none` and `visibility: hidden`?

**Interview Answer (Simple):**
- **`display: none`:** The element is completely removed from the page layout and **does not take any space**.
- **`visibility: hidden`:** The element is invisible, but **still takes up space** on the page.

**Example:**
```css
.removed {
  display: none;       /* Gone from layout, 0 space */
}

.invisible {
  visibility: hidden;  /* Invisible, space preserved */
}
```

**Hindi Summary:**
`display: none` element ko page se poori tarah hata deta hai aur woh koi space nahi leta, jabki `visibility: hidden` element ko sirf invisible karta hai lekin uski jagah page par bani rehti hai.
