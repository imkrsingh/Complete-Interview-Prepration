# JS21. Event Bubbling, Capturing and Event Delegation in JavaScript

**Interview Answer (Simple):**
- **Event Bubbling:** Event starts from the target element and moves upward to parent elements (default behavior).
- **Event Capturing:** Event starts from the outer parent and moves downward to the target element.
- **In one line:** Event bubbling propagates events from child to parent, while event capturing propagates events from parent to child.

**Direction:**
- **Capturing:** Parent -> Child
- **Bubbling:** Child -> Parent

**Key Points:**
- **Event Delegation:** Uses bubbling to attach **one** listener on a parent (`<ul>`) instead of 1,000 listeners on children (`<li>`), checking `e.target`.
- **`e.stopPropagation()`:** Stops the event from bubbling/capturing further.
- **Enable Capturing:** Pass `{ capture: true }` as the third argument to `addEventListener`.

**Example:**
```js
// Event Delegation (Bubbling: Child -> Parent)
document.getElementById("todo-list").addEventListener("click", (e) => {
  const btn = e.target.closest("button");
  if (btn) console.log("Clicked:", btn.dataset.id);
});
```

**Hindi Summary:**
Event Bubbling (default) mein event **Child -> Parent** upar jaata hai, jabki Event Capturing mein **Parent -> Child** neeche aata hai. Isi bubbling ko use karke **Event Delegation** mein sirf parent par 1 listener lagate hain.
