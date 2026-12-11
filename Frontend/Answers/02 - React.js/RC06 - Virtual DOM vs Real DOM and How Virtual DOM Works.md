# RC06. Virtual DOM vs Real DOM and How Virtual DOM Works

**Interview Answer (Simple):**
- **Virtual DOM:** Virtual DOM is a lightweight copy of the real DOM that React stores in memory. React updates this first, compares it with the previous one (diffing), and then efficiently updates only the changed parts in the real DOM.
- **Real DOM:** Real DOM is a tree-like structure in the browser that represents all the HTML elements of a webpage.

**Why do we need Virtual DOM?**
- Real DOM updates are slow
- Virtual DOM makes updates faster
- Better performance

**Example:**
```text
State changes -> New Virtual DOM created -> Diff with previous Virtual DOM
              -> Update ONLY changed nodes in Real DOM
```

**Hindi Summary:**
**Real DOM** browser ka HTML tree hai jisko direct update karna slow hota hai. **Virtual DOM** memory mein Real DOM ki lightweight copy hai—React pehle usse compare (diff) karke sirf badle hue part ko Real DOM mein update karta hai.
