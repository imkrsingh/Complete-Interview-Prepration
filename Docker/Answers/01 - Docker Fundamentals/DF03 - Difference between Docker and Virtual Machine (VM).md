# DF3. Difference between Docker and Virtual Machine (VM)

**Interview Answer (Simple):**
A Virtual Machine virtualizes an entire computer, including a full guest operating system on top of a hypervisor, which takes gigabytes of RAM and minutes to boot. Docker containers share the host machine's OS kernel and only package the app and its dependencies. Because there is no separate guest OS, containers use much less memory and start in milliseconds or seconds.

**Key Points:**
- VMs include a full Guest OS; Docker shares the Host OS kernel.
- VMs take GBs of space and minutes to boot; containers take MBs and seconds.
- VMs provide hardware-level isolation; containers provide process-level isolation.
- You can run many more containers than VMs on the same server.

**Example:**
```text
Virtual Machine:  [App] -> [Guest OS] -> [Hypervisor] -> [Host OS]
Docker Container: [App] -> [Docker Engine] -> [Host OS Kernel]
```

**Hindi Summary:**
VM mein har machine ke liye ek alag poora OS install hota hai, isliye woh heavy aur slow hota hai.
Docker container host ke OS kernel ko share karta hai aur sirf app aur dependencies rakhta hai.
Is wajah se Docker bahut fast start hota hai aur kam RAM aur disk leta hai.
