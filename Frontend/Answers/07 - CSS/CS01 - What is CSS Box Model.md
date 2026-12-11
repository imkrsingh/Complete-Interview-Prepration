# CS01. What is CSS Box Model?

**Interview Answer (Simple):**
The **CSS Box Model** is the structure of an element including its **content**, **padding**, **border**, and **margin**.

**Key Points:**
- **Content:** The actual text or image inside the element.
- **Padding:** Space inside the element (between content and border).
- **Border:** The border surrounding the padding and content.
- **Margin:** Space outside the element (separating it from other elements).
- Tip: `box-sizing: border-box;` keeps `width` and `height` inclusive of content, padding, and border.

**Example:**
```css
.box {
  width: 200px;
  padding: 16px;
  border: 2px solid #333;
  margin: 20px;
  box-sizing: border-box;
}
```

**Hindi Summary:**
CSS Box Model har HTML element ka structure hota hai jisme 4 parts hote hain: **Content**, **Padding**, **Border**, aur **Margin**.
