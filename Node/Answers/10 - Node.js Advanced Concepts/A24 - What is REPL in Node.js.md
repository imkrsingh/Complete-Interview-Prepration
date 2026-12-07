# A24. What is REPL in Node.js?

**Interview Answer (Simple):**
REPL stands for **Read–Eval–Print–Loop**, which is Node.js's built-in interactive command-line playground.
When you run `node` in your terminal without a file name, it opens the REPL where it **reads** a line of JavaScript, **evaluates** (runs) it, **prints** the result, and **loops** back for the next line.
Developers use it to quickly test JavaScript snippets, regular expressions, or built-in modules like `crypto` and `path` without creating a separate file.
Node also provides a `repl` core module so you can even embed a custom interactive shell inside your own CLI tools.

**Key Points:**
- **Read-Eval-Print-Loop:** interactive Node shell started by typing `node` in a terminal.
- Useful shortcuts: `.help`, `.exit` (or Ctrl+D), `.clear`, `.save file.js`, and `.load file.js`.
- The special variable `_` holds the result of the last expression you ran.
- You can create your own custom CLI prompt in code using `require('repl').start()`.

**Example:**
```text
$ node
> 2 + 2
4
> _ * 10
40
> .exit
```

**Hindi Summary:**
REPL ka matlab hai Read-Eval-Print-Loop — terminal mein sirf `node` likhne par khulne wala interactive JavaScript shell.
Ye aapki line padhta hai, run karta hai, output print karta hai, aur agle command ka wait karta hai — quick testing ke liye bahut useful hai.
Isme `_` pichhla result rakhta hai, `.help`/`.exit`/`.save` commands milte hain, aur `repl` module se custom CLI bhi bana sakte hain.
