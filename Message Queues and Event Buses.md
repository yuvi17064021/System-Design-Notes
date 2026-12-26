# System Design Notes: Message Queues & Event Buses (Quant Dev Edition)

In quantitative finance and trading systems, "queues" span a much wider latency spectrum than in standard web engineering—ranging from **nanosecond lock-free ring buffers** on the hot path to **distributed event logs** for tick capture and backtesting.

> **Quant Interview Rule of Thumb:** Never put a network-based broker (RabbitMQ, Kafka, SQS) on the **order execution hot path**. Use **lock-free IPC/shared memory** (Aeron, LMAX Disruptor) for sub-microsecond trading loops, **Kafka** for market data replay/tick capture, and **RabbitMQ/Solace** for middle-office trade lifecycle workflows.

---

## 1. The 5 Categories of Queues in Quant Systems

### 1. Ultra-Low-Latency IPC & Ring Buffers (The Hot Path)
Instead of TCP/IP sockets and kernel context switches, these pass messages via shared memory (`/dev/shm`), memory-mapped files, or kernel-bypass networking (Solarflare OpenOnload / DPDK).
* **Latency:** Nanoseconds to single-digit microseconds.
* **Best for:** Market data ingestion (ITCH/FIX parsers), strategy signal generation, order routers, and pre-trade risk checks.
* **Examples:** **Aeron**, **LMAX Disruptor**, **Chronicle Queue**, custom C++ `std::atomic` SPSC/MPSC ring buffers.

### 2. Distributed Event Streaming Platforms (Tick Capture & Replay)
Append-only distributed logs that retain data on disk for days or years, allowing multiple downstream consumers to read and rewind streams independently.
* **Latency:** Single-digit milliseconds.
* **Best for:** Historical tick capture, real-time PnL/risk aggregation, compliance audit logs, and deterministic backtesting replay.
* **Examples:** **Apache Kafka**, **Redpanda** (C++ Kafka-compatible alternative without JVM GC pauses), **Apache Pulsar**.

### 3. Enterprise & Traditional Message Brokers (Middle/Back Office)
Smart brokers that handle complex topic routing, message acknowledgments, and guaranteed delivery, deleting messages once consumed.
* **Latency:** Milliseconds.
* **Best for:** Post-trade clearing, settlement workflows, trade allocations, and decoupling internal enterprise services.
* **Examples:** **Solace PubSub+** (heavily used on Wall Street), **RabbitMQ**, **IBM MQ**, **TIBCO EMS**.

### 4. In-Memory Data Stores & Lightweight Pub/Sub
RAM-backed messaging with minimal routing overhead, often used for ephemeral state distribution across research or execution dashboards.
* **Latency:** Sub-millisecond (over local network).
* **Best for:** Broadcasting real-time risk metrics/Greeks to trader UIs, model parameter updates, and lightweight worker coordination.
* **Examples:** **Redis** (Streams / PubSub), **NATS**, **ZeroMQ** (brokerless socket library).

### 5. Managed Cloud Queues (Quant Research & Batch Compute)
Serverless queues hosted by cloud providers that scale elastically without infrastructure management.
* **Latency:** Tens of milliseconds.
* **Best for:** Orchestrating massive parallel grid jobs (e.g., Monte Carlo simulations, hyperparameter sweeps, end-of-day risk runs).
* **Examples:** **AWS SQS**, **Google Cloud Pub/Sub**.

---

## 2. Quant-Focused Comparison Table

| Attribute | Aeron / Disruptor | Apache Kafka / Redpanda | Solace / RabbitMQ | Redis / ZeroMQ | AWS SQS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Typical Latency** | ~50 ns – 5 µs | ~2 – 10 ms | ~1 – 5 ms | ~100 µs – 1 ms | ~10 – 50 ms |
| **Transport / Medium** | Shared Memory / UDP | TCP + Sequential Disk I/O | TCP + Memory/Disk | TCP / In-Process | HTTP / Cloud API |
| **GC / Jitter Risk** | Zero-allocation (Predictable) | JVM GC risk (Kafka); Zero-GC (Redpanda) | Moderate (Erlang/JVM) | Low (C/C++) | High (Network jitter) |
| **Message Lifespan** | Overwritten in ring buffer / persisted to mmap | Retained for days/weeks (Replayable) | Deleted upon ACK | Ephemeral (RAM) | Deleted upon ACK |
| **Ordering Guarantee** | Strict FIFO per ring/stream | Strict FIFO per partition | FIFO per single queue | Best-effort / Stream order | Standard: Best-effort; FIFO: Strict |
| **Primary Quant Domain** | HFT / Algorithmic Execution | Tick Data / Audit / Risk | Middle & Back Office | Trader GUIs / Signals | Cloud Research / Grid |

---

## 3. Key Architectural Trade-Offs (Interview Talking Points)

### 1. Kernel Bypass & Zero-Copy vs. OS Network Stack
* **Standard Brokers (RabbitMQ, Kafka):** Rely on the OS kernel network stack, triggering system calls, context switches, and buffer copies—adding tens of microseconds of tail latency (p99/p99.9 jitter).
* **Quant IPC (Aeron, Chronicle Queue):** Write directly to memory-mapped files or use user-space networking so the CPU never context-switches, avoiding garbage collection pauses and cache misses.

### 2. Replayability & Deterministic Backtesting (Log vs. Queue)
* **Event Logs (Kafka, Chronicle Queue):** Essential when a quantitative researcher needs to **replay Tuesday's exact market data stream** through a new strategy version or recover a crashed risk engine by replaying events from market open.
* **Destructive Queues (RabbitMQ, SQS):** Once a settlement instruction is processed and ACKed, it is gone. Good for task execution, bad for time-series reconstruction.

### 3. Tail Latency (p99.9) vs. Average Throughput
* In web apps, an occasional 50 ms Garbage Collection pause is fine. In automated market making, a 50 ms pause means getting "picked off" on stale quotes.
* **Interview Tip:** Always mention **tail latency** and **garbage collection (GC)** when comparing JVM-based tools (standard Kafka/ActiveMQ) against C++/zero-allocation alternatives (Redpanda, Aeron, C++ ring buffers).

### 4. Backpressure & Slow Consumers
* What happens when an exchange feed spikes at market open (1M+ messages/sec) and a downstream risk consumer slows down?
  * **Pull-based (Kafka):** Consumers pull at their own pace; messages safely buffer on disk without crashing the broker.
  * **Push-based (RabbitMQ / Ring Buffers):** Needs explicit flow control (prefetch limits in RabbitMQ, or dropping/conflating stale market ticks in a trading ring buffer—since old prices are useless).

---

## 4. When to Use What in a Quant Dev Interview

### Scenario A: Designing an Automated Order Execution / Market-Making Engine
* **Use:** **LMAX Disruptor / Custom Lock-Free Ring Buffer** (intra-process) or **Aeron / Chronicle Queue** (inter-process).
* **Why:** Sub-microsecond latency, zero heap allocations (no GC spikes), strict mechanical sympathy with CPU L1/L2 caches, and deterministic sequencing.

### Scenario B: Designing a Market Data Capture & Real-Time Risk System
* **Use:** **Apache Kafka** or **Redpanda**.
* **Why:** Handles millions of ticks per second, persists raw market data to disk for compliance/audit trails, and lets multiple independent consumers (real-time PnL, VaR engine, tick database writer) read the exact same stream without affecting each other.

### Scenario C: Designing a Post-Trade Clearing, Settlement, or FIX Gateway Routing System
* **Use:** **Solace PubSub+**, **RabbitMQ**, or **IBM MQ**.
* **Why:** Requires complex topic/header-based routing (e.g., routing trades by asset class, desk, or counterparty), transactional acknowledgments, and dead-letter queues (DLQs) for failed trade bookings.

### Scenario D: Broadcasting Live Greeks, PnL, or Alerts to Trader Dashboards
* **Use:** **Redis Pub/Sub** or **ZeroMQ / NATS**.
* **Why:** Ultra-fast fan-out to dozens of UI clients where showing the *latest* state matters most, and dropping a single intermediate update during a spike is harmless.

### Scenario E: Running Overnight Monte Carlo Simulations or Alpha Backtest Sweeps
* **Use:** **AWS SQS** (or **RabbitMQ** worker pools).
* **Why:** Embarrassingly parallel batch jobs where each message represents a simulation task (`{symbol: "AAPL", date: "2026-05-12"}`), needing automatic retries if a spot instance terminates.