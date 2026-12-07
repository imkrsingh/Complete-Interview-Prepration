# MS2. What is Monolithic Architecture?

**Interview Answer (Simple):**
A monolithic architecture means the entire application is built as one single codebase and deployed as one single unit. All features like login, products, orders, and payments live inside the same project and usually share one database. Because everything runs together, it is simple to start, test, and deploy in the beginning. However, as the app grows very large, even a small change requires rebuilding and redeploying the whole app.

**Key Points:**
- **Single unit:** One codebase, one build, and one running process for all features.
- **Shared memory & DB:** Features call each other directly in code and use one database.
- **Great at the start:** Very easy to develop, test, and debug for small teams.
- **Analogy:** Like a single all-in-one kitchen — easy to manage for 5 guests, but chaotic when 50 chefs work in the same room.

**Example:**
```text
One App -> [ Auth + Products + Orders + Payments ]
                   |
             One Database
```

**Hindi Summary:**
Monolith matlab poori application ek hi codebase aur ek hi server process mein hoti hai.
Shuruat mein banana aur test karna bahut aasan hota hai kyunki sab kuch ek jagah rehta hai.
Lekin app badi hone par ek chhota change karne ke liye bhi poori app dobara deploy karni padti hai.
