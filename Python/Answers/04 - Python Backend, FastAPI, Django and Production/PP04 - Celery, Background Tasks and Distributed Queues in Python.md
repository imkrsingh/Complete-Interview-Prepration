# PP04. Celery, Background Tasks and Distributed Queues in Python

**Interview Answer (Simple):**
In web backends, heavy or slow operations—like sending emails, generating PDFs, or processing videos—should not block HTTP request-response cycles. **FastAPI `BackgroundTasks`** runs lightweight tasks in the same process after sending the response, which is great for simple fire-and-forget work but does not survive server restarts or scale across machines. **Celery** is a distributed task queue where your web app (producer) pushes task messages to a **broker** (like Redis or RabbitMQ), separate **worker processes** execute them asynchronously, and an optional **result backend** stores return values or task states. Celery supports retries with exponential backoff, scheduled jobs (**Celery Beat**), rate limiting, and horizontal scaling across servers.

**Key Points:**
- **FastAPI `BackgroundTasks` vs Celery:** Use `BackgroundTasks` for quick, non-critical in-process work (e.g., writing an audit log). Use Celery (or Dramatiq/RQ/ARQ) when you need durability, retries, distributed workers, or heavy CPU/IO processing.
- **Core Celery Architecture:** Producer (Web API) -> Message Broker (Redis / RabbitMQ) -> Celery Workers -> Result Backend (Redis / Postgres, optional).
- **Production Best Practices:** Make tasks **idempotent** (safe to run twice if retried), pass IDs instead of large objects in payloads, set `acks_late=True` for crash safety, and configure `autoretry_for` with `retry_backoff=True`.
- **Periodic Tasks:** **Celery Beat** acts as a cron scheduler that enqueues tasks at fixed intervals.

**Example:**
```python
# Runnable simulation of a Producer -> Queue -> Worker with Retry & Backoff
import queue
import time
from dataclasses import dataclass

@dataclass
class TaskMessage:
    task_name: str
    payload: dict
    retries: int = 0
    max_retries: int = 2

broker: queue.Queue[TaskMessage] = queue.Queue()

def send_email_task(payload: dict, attempt: int):
    # Simulate transient failure on first attempt
    if attempt == 0:
        raise ConnectionError("SMTP timeout")
    print(f"Email sent to {payload['to']} on attempt {attempt + 1}")

TASK_REGISTRY = {"send_email": send_email_task}

# Producer (Web API enqueues and returns immediately)
broker.put(TaskMessage(task_name="send_email", payload={"to": "user@example.com"}))
print("API responded 202 Accepted immediately")

# Worker loop
while not broker.empty():
    msg = broker.get()
    fn = TASK_REGISTRY[msg.task_name]
    try:
        fn(msg.payload, msg.retries)
    except Exception as exc:
        if msg.retries < msg.max_retries:
            msg.retries += 1
            print(f"Retrying {msg.task_name} (attempt {msg.retries + 1}) due to: {exc}")
            broker.put(msg)
        else:
            print(f"Task {msg.task_name} moved to Dead Letter Queue: {exc}")

# Output:
# API responded 202 Accepted immediately
# Retrying send_email (attempt 2) due to: SMTP timeout
# Email sent to user@example.com on attempt 2
```

**Hindi Summary:**
Chhote aur fast kaam (jaise logging) ke liye FastAPI ka `BackgroundTasks` kaafi hai, lekin agar server restart hone par bhi task lost na ho aur multiple workers par scale ho sake, toh **Celery** use karte hain. Celery mein Web API task ko **Broker** (Redis/RabbitMQ) mein daalta hai, aur alag **Workers** usse background mein execute karte hain—with retries, backoff, aur Celery Beat scheduling.
