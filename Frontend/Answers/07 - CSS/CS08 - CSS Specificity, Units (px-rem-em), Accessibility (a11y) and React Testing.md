# CS08. CSS Specificity, Units (px-rem-em), Accessibility (a11y) and React Testing

**Interview Answer (Simple):**
- **CSS Specificity Order:** Inline styles (`1000`) > ID (`#id`, `100`) > Class/Attribute/Pseudo-class (`.btn`, `:hover`, `10`) > Element (`div`, `1`). Avoid `!important` unless overriding third-party styles.
- **CSS Units:** `px` (fixed), **`rem`** (relative to root `<html>` font-sizeâ€”best for typography & spacing accessibility), **`em`** (relative to parent element's font-size), `vw/vh` (viewport %).
- **Accessibility (`a11y`):** Use semantic HTML (`<button>`, `<nav>`, `<main>`), `alt` text on images, proper `<label htmlFor>`, keyboard Tab navigation, and `aria-label` for icon-only buttons.
- **Frontend Testing:** Use **Jest / Vitest + React Testing Library** (test user behavior like `getByRole` & clicks, not internal state) and **Cypress / Playwright** for End-to-End (E2E) flows.

**Key Points:**
- **RTL Golden Rule:** Query elements the way a user sees them (`screen.getByRole("button", { name: /submit/i })`).
- **Accessible Clickables:** Never use `<div onClick={...}>` for buttonsâ€”use `<button>` so keyboard `Enter`/`Space` and screen readers work automatically.

**Example:**
```jsx
// React Testing Library + Accessible Button
<button type="button" aria-label="Close modal" onClick={onClose}>âœ•</button>
```

**Hindi Summary:**
CSS Specificity: Inline > ID > Class > Element. Responsive typography ke liye `rem` best hai, Accessibility ke liye semantic tags (`<button>`, `<label>`, `aria-label`) use karein, aur testing ke liye **React Testing Library + Playwright/Cypress** use hota hai.

