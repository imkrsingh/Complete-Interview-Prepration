# CS03. What are Display Properties in CSS?

**Interview Answer (Simple):**
The CSS `display` property controls how an element is rendered and how it behaves in the layout flow.

**Common Display Values:**
- `block` — takes full width, starts on a new line
- `inline` — takes only needed width, stays on same line (ignores width/height)
- `inline-block` — stays on same line like `inline`, but supports `width`/`height`
- `flex` — enables Flexbox 1D layout
- `grid` — enables CSS Grid 2D layout
- `none` — completely hides and removes the element from layout

**Example:**
```css
.hidden {
  display: none;
}

.row {
  display: flex;
}
```

**Hindi Summary:**
CSS `display` property decide karti hai ki element page par kaise render aur layout hoga. Common values hain: `block`, `inline`, `inline-block`, `flex`, `grid`, aur `none`.
