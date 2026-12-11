# CS07. Flexbox vs CSS Grid (Complete Guide)

**Interview Answer (Simple):**
- **What is Flexbox?** **Flexbox** is a CSS layout model that makes it easy to arrange elements in a row or column (**1D**).
  - **Important Flexbox Properties:**
    1. **Flex Container Properties (on parent):** `display: flex`, `flex-direction`, `justify-content`, `align-items`, `flex-wrap`, `gap`
    2. **Flex Item Properties (on children):** `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`, `order`
- **What is Grid in CSS?** **CSS Grid** is a **two-dimensional** layout system used to design layouts using rows and columns.
  - **Why use CSS Grid?** We use CSS Grid to design complex, responsive layouts using rows and columns.
- **Difference between Flexbox and Grid:** Flexbox is used for **one-direction** layouts (row *or* column), while Grid is used for **two-direction** layouts (rows *and* columns).

**Example:**
```css
/* Flexbox (1D row) */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* CSS Grid (2D rows + columns) */
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

**Hindi Summary:**
**Flexbox** one-direction (row ya column) layout ke liye use hota hai (container properties parent par aur item properties children par lagti hain), jabki **CSS Grid** two-direction (rows aur columns dono) complex responsive layouts banane ke liye use hota hai.
