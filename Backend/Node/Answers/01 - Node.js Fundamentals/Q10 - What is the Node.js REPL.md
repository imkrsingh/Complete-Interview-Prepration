# Q10. What is the Node.js REPL?

**Interview Answer (Simple):**
REPL stands for Read, Eval, Print, and Loop—it is an interactive command-line shell built into Node.js.
When you type `node` in your terminal without a filename, the REPL opens and lets you type JavaScript line by line to see instant results.
It reads your input, evaluates (runs) it, prints the output, and loops back to wait for your next line.

**Key Points:**
- Start it by typing `node` in your terminal; exit with `.exit` or `Ctrl + C` twice.
- Useful for testing small JS logic, math, regex, or built-in modules without creating a file.
- The special variable `_` holds the result of your previous expression.
- Handy built-in commands include `.help`, `.clear`, and `.save file.js`.

**Example:**
```bash
$ node
> 2 + 3
5
> "hello".toUpperCase()
'HELLO'
> .exit
```

**Hindi Summary:**
REPL ka matlab Read–Eval–Print–Loop hai—ye Node.js ka interactive terminal shell hai.
Terminal mein sirf `node` likhne par ye khulta hai jahan aap bina file banaye turant chhote JS code test kar sakte hain, aur `.exit` se bahar nikal sakte hain.
