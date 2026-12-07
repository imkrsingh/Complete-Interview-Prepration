# A23. What is the difference between spawn(), exec() and fork()?

**Interview Answer (Simple):**
All three methods come from Node's `child_process` module to run external tasks outside the main Event Loop, and the main difference is how they handle output and communication.
`spawn()` runs a command directly without a shell and **streams** output chunk by chunk, making it best for long-running jobs or large data like `ffmpeg` or `git`.
`exec()` runs a command inside a **shell** and buffers the entire output in memory (up to a 1 MB default limit), so it's only good for quick commands with tiny output—and unsafe with untrusted user input.
`fork()` is a special version of `spawn()` specifically for launching another **Node.js script** with a built-in message channel (IPC) so parent and child can send JS objects back and forth.

**Key Points:**
- `spawn(cmd, args)` -> streams output (low RAM), no shell by default (safer against command injection).
- `exec(cmd, cb)` -> runs via shell, buffers full output in memory (`maxBuffer` default 1 MB).
- `fork(file)` -> starts a new Node.js process with `.send()` and `.on('message')` IPC built in.
- Pick `spawn` for large output, `exec` for short shell scripts, and `fork` for parallel Node scripts.

**Example:**
```js
const { spawn, exec, fork } = require('child_process');
spawn('git', ['status']).stdout.on('data', (d) => console.log(d.toString()));
exec('node -v', (err, stdout) => console.log(stdout));
const child = fork('./worker.js'); child.send({ task: 'start' });
```

**Hindi Summary:**
`spawn()` output ko chunks mein stream karta hai aur bina shell ke chalta hai — bade ya long processes (`ffmpeg`, `git`) ke liye safe aur best hai.
`exec()` shell ke andar chalta hai aur poora output memory mein buffer karta hai — sirf chhote commands ke liye, par user input se command injection ka risk rehta hai.
`fork()` naya Node.js child process banata hai jisme built-in IPC channel (`send`/`message`) hota hai.
