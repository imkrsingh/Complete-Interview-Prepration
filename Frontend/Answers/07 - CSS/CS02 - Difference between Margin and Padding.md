# CS02. Difference between Margin and Padding?

**Interview Answer (Simple):**
- **Margin:** Space **outside** an element (creates distance between neighboring elements).
- **Padding:** Space **inside** an element (creates distance between the content and the element's border).

**Key Points:**
- Padding is affected by the element's background color; Margin is always transparent.
- Margin can have negative values and collapses vertically; Padding cannot be negative.

**Example:**
```css
.card {
  padding: 20px; /* inner space */
  margin: 16px;  /* outer space */
}
```

**Hindi Summary:**
**Margin** element ke **bahar** ka space hota hai aur **Padding** element ke **andar** (content aur border ke beech) ka space hota hai.
