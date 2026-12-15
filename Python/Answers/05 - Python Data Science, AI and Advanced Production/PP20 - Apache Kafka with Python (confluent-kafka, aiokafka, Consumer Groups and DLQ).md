# PP20. Apache Kafka with Python (confluent-kafka, aiokafka, Consumer Groups and DLQ)

**Interview Answer (Simple):**
Apache Kafka is a distributed, fault-tolerant event streaming platform used to decouple services and process high-throughput real-time data. In Python, **`confluent-kafka`** (a fast C-extension wrapper around `librdkafka`) is the standard choice for synchronous high-throughput producers and consumers, while **`aiokafka`** is used in `asyncio` services like FastAPI. Kafka scales consumption using **Consumer Groups** (each partition in a topic is read by at most one consumer in a group) and handles poison/failed messages safely using retries plus a **Dead Letter Queue (DLQ)** so a single bad event never blocks the entire partition.

**Key Points:**
- **`confluent-kafka` vs `aiokafka`:** `confluent-kafka` wraps C `librdkafka` for maximum throughput and low CPU overhead in sync workers; `aiokafka` provides native `async/await` (`AIOKafkaProducer`, `AIOKafkaConsumer`) for non-blocking `asyncio` apps.
- **Topics, Partitions & Ordering:** A topic is split into partitions; Kafka guarantees strict message ordering **only within a single partition** (use a consistent `key`, like `user_id`, so related events land in the same partition).
- **Consumer Groups & Rebalancing:** Multiple consumer instances sharing the same `group.id` split partitions among themselves for parallel processing. Adding/removing consumers triggers a rebalance.
- **Offset Commit & Delivery Semantics:** Disable `enable.auto.commit` in critical pipelines and commit offsets manually *after* processing succeeds to achieve **at-least-once** delivery (pair with idempotent consumers to avoid duplicate side effects).
- **Dead Letter Queue (DLQ):** If a message fails deserialization or business validation after bounded retries, publish it to `<topic>.dlq` with error metadata (exception, partition, offset, timestamp) and commit the original offset so the consumer keeps moving.

**Example:**
```python
# --- Production patterns (confluent-kafka & aiokafka) ---
# Sync (confluent-kafka):
#   from confluent_kafka import Producer, Consumer
#   producer = Producer({"bootstrap.servers": "localhost:9092", "acks": "all", "enable.idempotence": True})
#   producer.produce("orders", key="user-42", value=b'{"order_id": 101}')
#   producer.flush()
#
# Async (aiokafka):
#   from aiokafka import AIOKafkaConsumer
#   consumer = AIOKafkaConsumer("orders", bootstrap_servers="localhost:9092", group_id="billing-svc", enable_auto_commit=False)

# --- Runnable Python simulation of Consumer Group + Manual Commit + DLQ ---
import json
from dataclasses import dataclass

@dataclass
class KafkaMessage:
    topic: str
    partition: int
    offset: int
    key: str
    value: bytes

def process_order(payload: dict) -> None:
    if payload.get("amount", 0) <= 0:
        raise ValueError(f"Invalid amount: {payload.get('amount')}")

def consume_with_dlq(messages: list[KafkaMessage], dlq_sink: list[dict]) -> list[int]:
    committed_offsets = []
    for msg in messages:
        try:
            data = json.loads(msg.value.decode("utf-8"))
            process_order(data)
            # Commit offset only after successful processing
            committed_offsets.append(msg.offset)
        except Exception as exc:
            # Route poison pill to DLQ with diagnostic metadata, then commit
            dlq_sink.append({
                "original_topic": msg.topic,
                "partition": msg.partition,
                "offset": msg.offset,
                "key": msg.key,
                "raw_value": msg.value.decode("utf-8", errors="replace"),
                "error": str(exc),
            })
            committed_offsets.append(msg.offset)
    return committed_offsets

batch = [
    KafkaMessage("orders", 0, 10, "u1", b'{"order_id": 1, "amount": 250}'),
    KafkaMessage("orders", 0, 11, "u2", b'{"order_id": 2, "amount": -5}'),
    KafkaMessage("orders", 0, 12, "u3", b"not-valid-json"),
]
dlq: list[dict] = []
committed = consume_with_dlq(batch, dlq)
print("Committed offsets:", committed)
print("DLQ count:", len(dlq), "| Errors:", [item["error"] for item in dlq])
# Output:
# Committed offsets: [10, 11, 12]
# DLQ count: 2 | Errors: ['Invalid amount: -5', 'Expecting value: line 1 column 1 (char 0)']
```

**Hindi Summary:**
Kafka distributed event streaming ke liye use hota hai. Python mein high-speed sync apps ke liye **`confluent-kafka`** aur `asyncio`/FastAPI apps ke liye **`aiokafka`** use karte hain. Parallel processing ke liye **Consumer Groups** hote hain (ek partition ek group ke ek hi consumer ko milta hai), aur agar koi message baar-baar fail ho toh use **Dead Letter Queue (DLQ)** mein bhejkar offset commit kar dete hain taaki pipeline block na ho.
