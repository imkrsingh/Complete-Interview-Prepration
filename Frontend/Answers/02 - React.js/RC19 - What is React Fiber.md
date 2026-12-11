# RC19. What is React Fiber?

**Interview Answer (Simple):**
**React Fiber** is the new rendering engine of React (introduced in React 16).
- Rendering is **asynchronous** (interruptible).
- It renders components in **small chunks** (units of work), allowing React to pause low-priority updates so high-priority user interactions (typing, clicks, animations) stay smooth at 60fps.

**Key Points:**
- Enables React 18/19 Concurrent features like `useTransition` and `Suspense`.

**Example:**
```text
Old Stack Reconciler: Renders entire tree synchronously (can freeze UI)
React Fiber Engine:   Splits work into small chunks -> yields for clicks/typing -> resumes
```

**Hindi Summary:**
React Fiber React ka modern rendering engine hai jo asynchronous hai aur rendering ko chhote chunks mein tod kar karta hai, taaki heavy renders ke beech user clicks/typing lag na hon.
