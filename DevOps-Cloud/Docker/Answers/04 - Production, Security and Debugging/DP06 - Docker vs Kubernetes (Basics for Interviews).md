# DP6. Docker vs Kubernetes (Basics for Interviews)

**Interview Answer (Simple):**
Docker and Kubernetes are not competitors—they work together. Docker is a platform for building, packaging, and running containers on a single machine. Kubernetes (K8s) is a container orchestrator that manages hundreds of Docker containers across a cluster of servers, handling auto-scaling, load balancing, and self-healing automatically.

**Key Points:**
- **Docker:** Builds images and runs containers on a single host.
- **Kubernetes:** Orchestrates and manages containers across multiple servers (nodes).
- Kubernetes handles auto-scaling, rolling updates, load balancing, and self-healing.
- Think of Docker as the ship/container, and Kubernetes as the captain managing the fleet.

**Example:**
```text
Docker:     Build image -> Run container on 1 server
Kubernetes: Take that Docker image -> Run 10 replicas across 5 servers,
            auto-restart failed pods, and load-balance traffic.
```

**Hindi Summary:**
Docker aur Kubernetes ek doosre ke competitor nahi hain, balki saath mein kaam karte hain.
Docker container banata aur ek machine par chalata hai, jabki Kubernetes multiple servers par hazaaron containers ko manage karta hai.
Kubernetes auto-scaling, load balancing, aur failed containers ko automatic restart karne ka kaam sambhalta hai.
