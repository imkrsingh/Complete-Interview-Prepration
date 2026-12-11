# MS17. What is Distributed Logging?

**Interview Answer (Simple):**
Distributed logging means collecting logs from every microservice into one central place so you can search them together. Since one user request may travel through 5 or 10 containers, logging into each server manually is impossible. By attaching a unique Request ID (Correlation ID) to every log line, you can filter once and trace the whole story of a request in seconds.

**Key Points:**
- **Central dashboard:** All services send logs to tools like ELK (Elasticsearch + Kibana) or Grafana Loki.
- **Structured JSON logs:** Log clean JSON (`requestId`, `userId`, `error`) instead of messy plain text.
- **Correlation ID:** Pass one shared request ID across services so every related log connects together.
- **Analogy:** Like CCTV cameras across an entire mall feeding into one security control room instead of checking each shop's TV one by one.

**Example:**
```text
Auth, Orders, Payment logs -> Shipper (FluentBit) -> Central Store (ELK / Loki)
Search "requestId=req-99" -> See every service's log for that user request
```

**Hindi Summary:**
Jab 10 microservices alag servers par chal rahi hon to har jagah jaake logs dekhna mushkil hota hai.
Distributed logging saare logs ko ek central dashboard (jaise ELK ya Loki) mein ikattha karta hai, aur ek Request ID se poori request ke logs ek saath mil jate hain.
