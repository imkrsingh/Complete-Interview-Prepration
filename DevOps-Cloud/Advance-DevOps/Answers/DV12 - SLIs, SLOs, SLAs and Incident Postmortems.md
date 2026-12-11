# DV12. SLIs, SLOs, SLAs & Incident Postmortems (SRE Basics)

**Interview Answer (Simple):**
- **SLI (Service Level Indicator):** A measurable metric of service health (e.g., `99.95%` successful HTTP requests, or p95 latency `< 200ms`).
- **SLO (Service Level Objective):** Internal reliability target for an SLI (e.g., "99.9% uptime per month") — leaves an **Error Budget** (`0.1%` allowed downtime for releases/experiments).
- **SLA (Service Level Agreement):** External legal contract with customers defining penalties/refunds if uptime drops below a stricter threshold (e.g., `99.5%`).
- **Blameless Postmortem:** After an outage, document root cause, timeline, impact, and action items to prevent recurrence — focusing on fixing systems, not blaming people.

**Example:**
```text
SLI = Actual p95 latency (180ms)
SLO = Internal goal (p95 < 250ms, 99.9% uptime)
SLA = Customer contract (99.5% uptime or service credit)
```

**Hindi Summary:**
**SLI** actual metric hai (jaise uptime % ya latency), **SLO** team ka internal target hai (Error Budget ke saath), aur **SLA** customer ke saath legal contract hai. Outage ke baad **Blameless Postmortem** mein system gaps aur prevention steps likhte hain.
