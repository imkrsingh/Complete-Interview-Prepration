# A20. What is the difference between Worker Threads and Cluster?

**Interview Answer (Simple):**
Cluster and Worker Threads both help you use multiple CPU cores, but they solve different problems.
**Cluster** starts multiple separate Node **processes**, each with its own memory, and shares the same network port—so it is used to scale a whole web server across CPU cores.
**Worker Threads** start multiple **threads inside a single process** that can share memory (`SharedArrayBuffer`), so they are used to offload heavy CPU work without blocking the main Event Loop.
In short, use Cluster (or PM2) to handle more HTTP traffic, and Worker Threads for heavy calculations like image resizing or parsing.

**Key Points:**
- **Cluster:** separate OS processes, isolated memory, shares one server port, crash-isolated.
- **Worker Threads:** threads inside one process, lighter startup, can share memory via `SharedArrayBuffer`.
- Communication: Cluster uses process IPC messages; Worker Threads use `postMessage` / `MessagePort`.
- In production, teams often run Cluster across CPU cores and Worker Threads for heavy CPU jobs.

**Example:**
```js
// Cluster: scale HTTP server across CPU cores
if (cluster.isPrimary) { os.cpus().forEach(() => cluster.fork()); }
else { require('./server'); }

// Worker Threads: offload heavy CPU task inside a process
new Worker('./resize-image.js', { workerData: { file } });
```

**Hindi Summary:**
Cluster mein multiple alag Node processes chalte hain (har ek ki alag memory) aur sab same port par HTTP requests handle karte hain — server scale karne ke liye.
Worker Threads ek hi process ke andar threads banate hain jo memory share kar sakte hain — heavy CPU tasks ke liye.
Traffic badhane ke liye Cluster use karo, aur image/crypto jaise heavy kaam ke liye Worker Threads.
