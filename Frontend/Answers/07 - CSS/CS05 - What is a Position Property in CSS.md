# CS05. What is a Position Property in CSS?

**Interview Answer (Simple):**
The CSS `position` property specifies how an element is positioned in a document (`relative`, `absolute`, `fixed`, `sticky`, plus default `static`).

**Position Values:**
1. **`relative`:** Positioned relative to its normal position.
2. **`absolute`:** Positioned relative to the nearest positioned parent (non-static ancestor).
3. **`fixed`:** Stays fixed on the screen (viewport), even when scrolling.
4. **`sticky`:** Scrolls normally, then stays fixed at a defined scroll offset (e.g., `top: 0`).

**Example:**
```css
.parent { position: relative; }
.badge  { position: absolute; top: 8px; right: 8px; }
.navbar { position: sticky; top: 0; }
.fab    { position: fixed; bottom: 20px; right: 20px; }
```

**Hindi Summary:**
CSS `position` property element ki positioning set karti hai: `relative` (apni normal position ke hisab se), `absolute` (nearest positioned parent ke hisab se), `fixed` (screen par fixed rehta hai scroll ke bawajood), aur `sticky` (pehle scroll hota hai aur ek point par chipak jaata hai).
