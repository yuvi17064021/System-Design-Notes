# Chapter 8: The Trouble with Distributed Systems

> **Core Takeaway:** On a single machine, things usually work or crash completely. In a distributed system, you deal with **partial failures**—parts of the system break unpredictably while everything else keeps running. With no shared memory, nodes only communicate over an unreliable network, creating three big traps in system design.

---

## 1. Unreliable Networks & Timeouts

* **The Core Ambiguity:** When Node A sends a request to Node B and gets no reply, Node A has no way of knowing whether:
  1. The request was lost on the network.
  2. Node B crashed.
  3. Node B actually processed the request, and the response got lost or delayed.
* **Timeouts Are Just a Guess:**
  * **Too short:** Triggers false alarms and unnecessary failovers—often causing cascading failures when nodes are already under heavy load.
  * **Too long:** Leaves users hanging on dead nodes.
* **Network Partitions (Split-Brain):** A network switch failure splits the cluster into two isolated halves that can't talk to each other, even though both halves are healthy and still serving traffic.

---

## 2. Unreliable Clocks (Never Trust Wall-Clock Timestamps for Ordering)

Every server has its own quartz crystal clock, and they drift apart. Even with **NTP (Network Time Protocol)** syncing, network delays mean clocks across machines can easily be off by tens or hundreds of milliseconds.

| Clock Type | What It Does | Safe for Distributed Ordering? |
| :--- | :--- | :--- |
| **Time-of-Day Clocks** (`System.currentTimeMillis()`) | Returns current calendar date/time synced with NTP. Can jump backward when NTP resets a fast clock. | **No.** Never use wall-clock timestamps for *"Last Write Wins"* across nodes—a newer write from a slightly slow clock gets silently overwritten by an older write from a fast clock. |
| **Monotonic Clocks** (`System.nanoTime()`) | Guaranteed to always move forward at a steady rate on a single machine. | **Single-node only.** Great for measuring timeouts/durations locally, completely meaningless across different servers. |

* **How Real Systems Solve This:**
  * **Logical Clocks (Lamport timestamps / Vector Clocks):** Count causal event order rather than wall-clock seconds.
  * **Google Spanner's TrueTime:** Uses GPS receivers and atomic clocks in every data center to bound clock uncertainty to `<7 ms`, then intentionally waits out the uncertainty window before committing transactions.

---

## 3. Process Pauses & Fencing Tokens

Even on a healthy server, a running thread can freeze mid-execution for seconds or minutes without realizing it—caused by **Stop-the-World Garbage Collection (GC)**, VM live migration, or heavy disk I/O swapping.

### The Split-Brain Disaster
1. Node 1 acquires a distributed lock/lease (e.g., from ZooKeeper or Redis) to act as leader and write to storage.
2. Right before writing, Node 1 hits a **15-second GC pause**.
3. Its lease expires. The cluster elects Node 2 as the new leader, and Node 2 starts writing data.
4. Node 1 wakes up from its GC pause, still thinking its lease is valid, and overwrites Node 2's data—corrupting the database.

### The Fix: Fencing Tokens
* Every time the lock service grants a lease, it also issues a strictly increasing number (**fencing token**)—e.g., Node 1 gets **Token 33**, and Node 2 gets **Token 34**.
* Every write sent to the storage layer must include the client's fencing token.
* When Node 1 wakes up and tries to write with **Token 33**, the storage server sees it has already processed **Token 34** and rejects Node 1's stale write.

---

## 🎯 Key Interview Questions & Answers

**1. I'm using Redis (`SET resource_name random_val NX PX 10000`) as a distributed lock so two workers don't charge a customer twice. Why can this still fail, and how do I fix it?**
> If Worker 1 hits a `>10s` GC pause right after grabbing the lock, the lock expires, Worker 2 grabs it, and both end up charging the customer. Fix it by validating **fencing tokens** at the database/payment layer, and always pass **idempotency keys** on every charge request.

**2. Why is "Last Write Wins" (LWW) using server timestamps dangerous in a multi-leader or leaderless database like Cassandra?**
> Because physical clocks drift across servers even with NTP—a write that happened later in real life can carry a smaller timestamp and be silently dropped.

**3. What is a Byzantine fault, and do normal web backends need to handle it?**
> A **Byzantine fault** is when a node actively lies, sends corrupted messages, or behaves maliciously. Standard data-center backends assume **crash-recovery faults** instead—you only need Byzantine fault tolerance for things like blockchains, aerospace systems, or untrusted P2P networks.

---

## 📺 Watchlist / Resources to Revisit
* [ ] *The Trouble with Distributed Systems | Chapter 8 – Last Minute Lecture (15-min visual summary of network partitions, NTP drift & fencing tokens)*
* [ ] *The Trouble with Distributed Systems | DDIA Chapter 8 – Ben Dicken (Deep dive into partial failures, process pauses & Byzantine faults)*
* [ ] *The Trouble with Distributed Systems - DDIA Book Review – Kunal Cholera (15-min interview recap of key failure modes)*
