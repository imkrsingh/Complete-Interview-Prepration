# MS3. What is the difference between Monolithic and Microservices Architecture?

**Interview Answer (Simple):**
In a monolith, all features sit inside one codebase, share one database, and get deployed together as one app. In microservices, each feature is a separate small app with its own database and its own deployment. A monolith is easier to build and test at the start, while microservices make it easier for big teams to scale and ship updates independently. The trade-off is that microservices add more setup and network complexity.

**Key Points:**
- **Deployment:** Monolith deploys the whole app at once; microservices deploy one service at a time.
- **Database:** Monolith usually uses one shared DB; microservices give each service its own DB.
- **Scaling:** Monolith scales the entire app; microservices scale only the busy service.
- **Failure impact:** One crash can bring down a monolith, while microservices isolate failures.
- **Analogy:** Monolith is one big bus (if the engine stops, nobody moves); microservices are separate taxis.

**Example:**
```text
Monolith:      [ Auth | Orders | Pay ] -> 1 Deploy, 1 DB
Microservices: [Auth]->DB   [Orders]->DB   [Pay]->DB
```

**Hindi Summary:**
Monolith mein sab kuch ek code aur ek database mein chalta hai, jabki microservices mein har feature alag service aur alag database hota hai.
Monolith start karne ke liye simple hai, par badi team aur high scale ke liye microservices better hote hain.
