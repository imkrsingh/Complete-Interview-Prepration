# MS7. What is Service Discovery?

**Interview Answer (Simple):**
Service Discovery is how microservices automatically find each other's current IP address and port without hardcoding them. In cloud systems, containers constantly restart or scale up and down, so their IP addresses keep changing. A Service Registry keeps a live list of where every healthy service is running so other services can always find it by name.

**Key Points:**
- **No hardcoded IPs:** Services call each other by name (like `payments-service`), not fixed IP addresses.
- **Live health updates:** New instances register on startup and get removed automatically if they crash.
- **Two ways:** Client-side (service asks registry, e.g., Consul/Eureka) and Server-side (load balancer routes it, e.g., Kubernetes Service).
- **Analogy:** Like your phone contacts app — you tap "Mom" instead of memorizing her number even if she changes her SIM card.

**Example:**
```text
1. Payments Service starts -> Registers IP 10.0.2.5 in Registry
2. Orders Service asks Registry: "Where is payments-service?"
3. Registry replies "10.0.2.5" -> Orders calls it
```

**Hindi Summary:**
Cloud mein services baar-baar restart aur scale hoti hain, isliye unka IP address badalta rehta hai.
Service Discovery ek live phonebook ki tarah kaam karta hai jisse ek service doosri service ko naam se dhoondh leti hai, bina IP hardcode kiye.
