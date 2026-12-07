# A22. How does Garbage Collection work?

**Interview Answer (Simple):**
Node.js uses V8's automatic Garbage Collector (GC) to free memory that your app is no longer using, so you don't allocate and free memory manually.
It works on a simple rule called **reachability**: starting from roots like globals, the active call stack, and closures, V8 keeps everything it can reach and deletes everything else.
To stay fast, V8 splits the heap into **New Space** (for fresh short-lived objects, cleaned very frequently and quickly) and **Old Space** (for objects that survive multiple checks, cleaned less often).
In Old Space, V8 uses Mark-Sweep-Compact (marking live objects, sweeping dead ones, and tidying up gaps) mostly in the background so your app pauses as little as possible.

**Key Points:**
- Root rule: if an object cannot be reached from globals, active functions, or closures, it gets collected.
- **Generational heap:** New Space uses fast Scavenge (minor GC); Old Space uses Mark-Sweep/Compact (major GC).
- Most objects die young (e.g., request variables), so quick New Space cleanups keep performance smooth.
- Increase max heap memory with `--max-old-space-size` (e.g., `node --max-old-space-size=4096 app.js`).
- A memory leak is not a broken GC—it happens when your code keeps objects reachable by mistake.

**Hindi Summary:**
Node.js mein V8 engine ka Garbage Collector khud unused memory ko free karta hai.
Ye roots (globals, call stack, closures) se check karta hai ki kaun se objects abhi bhi reachable hain, aur baaki sab delete kar deta hai.
Naye short-lived objects New Space mein jaldi clean hote hain, aur lambe tikne wale objects Old Space mein Mark-Sweep-Compact se saaf hote hain.
