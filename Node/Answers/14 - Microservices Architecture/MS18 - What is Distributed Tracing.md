# MS18. What is Distributed Tracing?

**Interview Answer (Simple):**
Distributed tracing follows a single user request as it hops across multiple microservices and records how long each step took. Every request gets a unique Trace ID, and each service or database call is saved as a Span with its start and end time. This gives you a clear timeline so you can immediately spot which service is causing a slowdown or error.

**Key Points:**
- **Trace & Span:** A **Trace** is the full path of one request; a **Span** is one single step (like a DB query).
- **Finds slow spots fast:** Shows a waterfall chart so you see right away if Payment took 2.5s out of 3s.
- **Popular tools:** OpenTelemetry (to capture data) with Jaeger, Zipkin, or Datadog (to view timelines).
- **Logging vs Tracing:** Logs tell you *what* happened; tracing shows the *route and timing* across services.
- **Analogy:** Like Amazon parcel tracking — you see every hub your package visited and exactly how long it waited at each hub.

**Example:**
```text
Trace #42 (Total 500ms):
|-- API Gateway (20ms) -> Orders Service (80ms) -> Payment Service (400ms - SLOW!)
```

**Hindi Summary:**
Distributed tracing ek single request ka poora rasta aur har service par laga time track karta hai.
Isse ek timeline chart milta hai jisse turant pata chal jata hai ki request kis service ya query ki wajah se slow hui.
