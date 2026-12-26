# Message Queues & Event Brokers: RabbitMQ vs. Kafka vs. Redis vs. SQS

The core difference comes down to **push vs. pull delivery** and **what happens to a message after it is read**.

If you are building a typical application and want to avoid unnecessary complexity, **start with a managed cloud queue (like AWS SQS) or RabbitMQ**, and only move to Kafka when you actually hit massive data volume or need to replay past events.

---

### Side-by-Side Comparison

| Attribute | RabbitMQ | Apache Kafka | Redis | Amazon SQS |
| :--- | :--- | :--- | :--- | :--- |
| **Core Model** | Smart broker, dumb consumer | Dumb broker, smart consumer | In-memory data structure | Serverless managed queue |
| **Message Lifespan** | Deleted once acknowledged | Kept for days or weeks | Ephemeral (RAM-based) | Deleted once processed |
| **Delivery Style** | Broker pushes to consumer | Consumer pulls from log | Push or fast poll | Consumer polls queue |
| **Throughput** | Tens of thousands / sec | Millions / sec | Hundreds of thousands / sec | Nearly unlimited (auto-scales) |
| **Setup Effort** | Moderate | High (complex cluster) | Very low | Zero (cloud hosted) |

---

### The 3 Key Architectural Differences

#### 1. Message Retention (Delete vs. Replay) `Core distinction`
Traditional brokers like [RabbitMQ](https://rabbitmq.com) and [Amazon SQS](https://amazon.com) act like a to-do list: once a worker finishes a task, the message is deleted forever. Event streams like [Apache Kafka](https://apache.org) act like a security camera recording: messages stay on disk for days, allowing multiple services to read the same data or rewind to replay past events.

#### 2. Routing Intelligence (Smart vs. Dumb Broker) `Traffic control`
RabbitMQ uses a "smart broker" that inspects message headers and routes them to specific queues based on complex rules. Kafka uses a "dumb broker" that simply writes bytes to a log as fast as possible, leaving it up to the consumers to track what they have read.

#### 3. Storage & Durability (Disk vs. RAM) `Speed vs. safety`
In-memory tools like [Redis](https://redis.io) keep messages in RAM for microsecond speed, meaning a server crash can wipe out unprocessed tasks. Disk-backed brokers like Kafka and RabbitMQ write data to storage drives, trading a tiny bit of latency for strict data safety.

---

### When to Use What

#### Use RabbitMQ for Complex Background Jobs `Best for task workers`
* **Choose it when:** You need to route specific tasks to different workers, schedule delayed retries, or handle priority queues.
* **Real-world example:** Processing video uploads, generating PDF invoices, or sending transactional emails.

#### Use Apache Kafka for High-Volume Data & Analytics `Best for big data`
* **Choose it when:** You have massive event streams, need multiple independent teams to consume the exact same data, or require strict message ordering.
* **Real-world example:** Tracking user clickstreams, ingesting IoT sensor data, or syncing database changes across microservices.

#### Use Redis for Fast, Lightweight Queues `Best for simplicity`
* **Choose it when:** You already use Redis for caching, want sub-millisecond speed, and can tolerate losing a few messages if the server reboots.
* **Real-world example:** Live chat notifications, updating real-time leaderboards, or simple background jobs in early-stage apps.

#### Use Cloud Queues (SQS / Pub/Sub) for Zero Maintenance `Best for cloud-native`
* **Choose it when:** You do not want to spend engineering hours managing servers, patching clusters, or configuring auto-scaling.
* **Real-world example:** Decoupling serverless functions (like AWS Lambda) or handling sudden traffic spikes in an e-commerce checkout flow.