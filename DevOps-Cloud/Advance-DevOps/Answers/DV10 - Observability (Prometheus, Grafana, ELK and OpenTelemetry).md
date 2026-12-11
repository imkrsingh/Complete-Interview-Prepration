# DV10. Observability: Prometheus, Grafana, ELK/EFK & OpenTelemetry

**Interview Answer (Simple):**
Observability rests on **Three Pillars** — **Metrics, Logs, and Traces**:
1. **Metrics (Prometheus + Grafana):** **Prometheus** scrapes time-series metrics (`/metrics` endpoint: CPU, memory, HTTP latency, error rates) and triggers alerts; **Grafana** visualizes them in dashboards.
2. **Centralized Logging (ELK / EFK Stack):** Collects logs from all containers/servers into **Elasticsearch**, shipped via **Logstash / Fluentd**, and searched in **Kibana** (or Grafana Loki).
3. **Distributed Tracing (OpenTelemetry + Jaeger/Tempo):** Tracks a single request across multiple microservices using a trace ID to pinpoint slow services.

**Example:**
```text
Metrics -> Prometheus scrapes /metrics -> Grafana Dashboards & Alerts
Logs    -> Fluentd/Filebeat -> Elasticsearch -> Kibana
Traces  -> OpenTelemetry SDK -> Jaeger / Tempo
```

**Hindi Summary:**
Observability ke 3 pillars hain: **Metrics** (**Prometheus** data collect karta hai aur **Grafana** dashboard dikhata hai), **Logs** (**ELK/EFK** stack saare servers ke logs ek jagah search karne deta hai), aur **Traces** (**OpenTelemetry** microservices ke beech request track karta hai).
