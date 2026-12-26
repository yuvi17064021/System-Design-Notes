# Chapter 9: Consistency and Consensus

> **Core Takeaway:** After seeing everything that can break in Chapter 8, Chapter 9 tackles the core question of distributed systems: **How do we get multiple unreliable nodes to agree on the truth?**

---

## 1. Linearizability vs. Serializability (Classic Interview Trap)

These two terms sound similar, so interviewers love testing whether I can separate them clearly:

| Guarantee | What It Protects | How It Works |
| :--- | :--- | :--- |
| **Linearizability (Strong / Atomic Consistency)** | Recency on a **single object/register** across replicas. | Makes a replicated system behave as if there is only **one single copy** of the data. Once one client reads a new value, every subsequent read by any client must also see that new value (zero stale reads). |
| **Serializability (Chapter 7)** | **Multi-object transactions** running concurrently. | Guarantees that concurrent transactions produce the same final state as if they had run sequentially one after another in *some* serial order (even if that order doesn't match real-world wall-clock time). |

* **Where Linearizability Is Non-Negotiable:** Leader election (stopping two nodes from both thinking they're leader), distributed locks, and uniqueness constraints (e.g., two users trying to claim the same username at the exact same millisecond).
* **The Cost & CAP Theorem:** Because network partitions (`P`) are unavoidable in real distributed systems, the **CAP Theorem** simply means: *when a network partition happens, you have to choose between Linearizability (`C`) and Availability (`A`).* Even when the network is healthy, linearizability slows down reads and writes because nodes have to coordinate over the network.

---

## 2. Ordering & Causal Consistency (The Sweet Spot)

* **Causal Consistency:** Preserves cause-and-effect order (e.g., if Comment B is a reply to Post A, everyone sees Post A before Comment B), while allowing unrelated events to happen in different orders. It's the **strongest consistency model that still stays available during a network partition** and avoids linearizability's latency hit.
* **Lamport Timestamps:** A simple pair `(counter, node_id)` passed along with every request that creates a total ordering consistent with causality—without relying on broken physical clocks.
  * *Catch:* Lamport timestamps only tell you the order *after the fact*; they can't enforce uniqueness constraints in real time without coordinating with other nodes.

---

## 3. Distributed Transactions & Two-Phase Commit (2PC)

When a single transaction has to update data across multiple database shards or services, you need atomic commit across nodes:

* **How 2PC Works:** A central **Coordinator** talks to all **Participants (shards)**:
  1. **Phase 1 (Prepare):** Coordinator asks every shard: *"Can you guarantee you can commit this transaction?"* Each shard grabs locks, writes to its WAL, and votes `Yes` or `No`.
  2. **Phase 2 (Commit / Abort):** If all voted `Yes`, Coordinator sends `Commit`. If even one voted `No`, Coordinator sends `Abort`.
* **The Fatal Flaw of 2PC:** If all participants vote `Yes` in Phase 1 and the Coordinator crashes before sending Phase 2, every shard is stuck holding locks indefinitely (**"in-doubt" state**) until the coordinator recovers—blocking other traffic and tanking availability.

---

## 4. Fault-Tolerant Consensus (Raft, Paxos, Zab)

Unlike 2PC (which blocks if the coordinator dies), true consensus algorithms (used under the hood by **ZooKeeper**, **etcd**, **Consul**, and **CockroachDB**) keep running as long as a **majority (quorum)** of nodes are alive (e.g., surviving `1` failure in a `3`-node cluster, or `2` failures in a `5`-node cluster):

* **How Raft Works:**
  * Nodes elect a leader using randomized election timeouts and strictly increasing **term numbers** (which act just like fencing tokens).
  * Every write must be replicated to a majority of nodes before the leader commits it.
  * If the leader crashes, a follower with an up-to-date log wins a majority vote in a new term and takes over automatically.

---

## 🎯 Key Interview Questions & Answers

**1. Explain the CAP theorem without using buzzwords.**
> In a distributed system, network links will eventually drop packets—a network partition. When a node is cut off from the primary, it has two choices: either reject requests to avoid returning stale data (**CP**), or keep serving potentially stale data so the app stays up (**AP**).

**2. Why is Two-Phase Commit (2PC) generally avoided in high-throughput microservices, and what do engineers use instead?**
> 2PC holds database locks across network round-trips and blocks indefinitely if the coordinator crashes. Microservices instead use the **Saga Pattern**—breaking a distributed transaction into local transactions with compensating rollback events if a later step fails.

**3. Why do ZooKeeper and etcd clusters always use an odd number of nodes (3 or 5) instead of an even number (4)?**
> A `4`-node cluster requires a majority of `3`, so it can only tolerate `4 - 3 = 1` node failure—the exact same fault tolerance as a `3`-node cluster, just with extra network overhead.

---

## 📺 Watchlist / Resources to Revisit
* [ ] *Chapter 9 Consistency and Consensus - Part 3 (Distributed Transactions & Consensus) (Leader election, split-brain prevention, 2PC & consensus)*
* [ ] *Distributed transactions - DDIA Chapter 9 (Visual walkthrough of linearizability using real-world replication lag examples)*
* [ ] *Consistency & Consensus Explained: System Design Course (Concise comparison of Two-Phase Commit vs. Raft and Paxos)*
