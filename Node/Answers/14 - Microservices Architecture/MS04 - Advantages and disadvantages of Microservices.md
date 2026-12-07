# MS4. What are the advantages and disadvantages of Microservices?

**Interview Answer (Simple):**
The main advantage of microservices is independence — teams can build, deploy, and scale each service separately, and if one service crashes, the rest of the app keeps running. You can also choose the best language or database for each service. The main disadvantage is complexity — managing many servers, network delays, debugging across services, and keeping data in sync is much harder than in a monolith.

**Key Points:**
- **Advantage — Scale & deploy faster:** Scale only busy services and ship updates without waiting for other teams.
- **Advantage — Fault isolation & flexibility:** One crash does not kill the whole app; use Node for APIs, Python for AI.
- **Disadvantage — High DevOps overhead:** Needs containers, monitoring, and logging for every service.
- **Disadvantage — Network & data complexity:** Network calls can fail, and transactions across services are harder.
- **Analogy:** Running 10 food stalls gives speed and variety, but needs way more coordination than running 1 kitchen.

**Example:**
```text
Pro: Orders scales 10x during a sale without scaling Profile service
Con: Finding why checkout failed means checking 5 different services
```

**Hindi Summary:**
Microservices ke bade faide hain: alag scaling, fast deployment, aur ek service fail hone par poori app band na hona.
Nuksan ye hai ki setup, monitoring, debugging aur alag databases ko sync rakhna kaafi complex ho jata hai.
