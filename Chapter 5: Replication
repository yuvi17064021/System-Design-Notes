# Chapter 5: Replication

> **Core Takeaway:** Replication means keeping copies of the same data on multiple machines over a network [0.1.2, 0.1.10]. We do it for three main reasons: **high availability** (surviving machine/network failures), **low latency** (keeping data geographically close to users), and **read scalability** (spreading read traffic across multiple nodes) [0.1.2, 0.1.12, 0.1.13, 0.1.14].

Almost every replicated database uses one of three architectures [0.1.2, 0.1.16]: **Single-Leader**, **Multi-Leader**, or **Leaderless**.

---

## 1. Single-Leader Replication (Primary-Replica)

*Used by: **PostgreSQL**, **MySQL**, **MongoDB**, **Kafka***

* **How it works:** One node is designated as the **Leader (Primary)** [0.1.2, 0.1.20]. All writes must go through the leader, which writes them locally and streams the change log to **Followers (Replicas)** [0.1.2, 0.1.21, 0.1.22]. Clients can read from either the leader or any follower [0.1.24].
* **Synchronous vs. Asynchronous:**
  * **Synchronous:** The leader waits for a follower to confirm the write before telling the client *"success."* [0.1.26, 0.1.27] Guarantees up-to-date data, but if that follower crashes or stalls, all writes block [0.1.29, 0.1.30].
  * **Asynchronous:** The leader returns *"success"* immediately without waiting for followers [0.1.32, 0.1.33]. Fast and resilient, but if the leader crashes before replicating, recent writes are permanently lost [0.1.33, 0.1.34, 0.1.35].
  * **Semi-Synchronous (Production standard):** One follower is synchronous (guaranteeing at least two nodes have the latest data), while all others are asynchronous [0.1.31, 0.1.32].
* **Failover Risks:** When the leader dies, promoting a follower to be the new leader is tricky [0.1.40, 0.1.41, 0.1.42]. With async replication, un-replicated writes are lost, and if the old leader comes back online unaware it was demoted, you get a **split-brain** scenario (two leaders accepting conflicting writes) [0.1.44, 0.1.45, 0.1.46].

---

## 2. Replication Lag & Eventual Consistency

When reads hit asynchronous followers, users can see stale data [0.1.2, 0.1.70, 0.1.75]. These are the three main lag anomalies and how to solve them:

| Anomaly | What Happens to the User | How to Solve It |
| :--- | :--- | :--- |
| **Read-Your-Own-Writes** | User updates their profile bio, hits refresh, and sees the old bio because the read hit a lagging follower [0.1.75, 0.1.76]. | Read the user's own editable profile from the leader (or route reads to the leader for ~1 min after a write) [0.1.78, 0.1.79]. |
| **Monotonic Reads** | User refreshes twice: first read hits a fresh follower (sees a new comment), second read hits a lagging follower (comment disappears—moving backward in time) [0.1.82, 0.1.83, 0.1.84]. | Pin each user to a consistent replica (e.g., hash `user_id` to always route them to the same follower) [0.1.86, 0.1.87]. |
| **Consistent Prefix Reads** | User sees an answer to a question before seeing the question itself because different partitions replicated at different speeds [0.1.89, 0.1.90, 0.1.91]. | Ensure causally related writes land on the same partition, or track causal dependencies explicitly. |

---

## 3. Multi-Leader Replication

* **How it works:** Multiple nodes accept writes (typically one leader per data center), and each leader asynchronously forwards its changes to the other leaders [0.1.2, 0.1.95, 0.1.98].
* **When to use it:**
  * **Multi-datacenter setups:** Lower write latency for global users since writes hit their local data center [0.1.2, 0.1.96, 0.1.97].
  * **Offline-first apps:** e.g., calendar apps on your phone acting as a local leader and syncing when reconnected [0.1.2, 0.1.99, 0.1.100, 0.1.377].
  * **Collaborative editing:** e.g., Google Docs [0.1.99, 0.1.378].
* **The Big Catch — Write Conflicts:** Two users in different data centers might edit the same record at the same time [0.1.2, 0.1.101, 0.1.380]. Common ways to resolve this:
  * **Last Write Wins (LWW):** Pick the write with the highest timestamp (simple, but silently drops concurrent data) [0.1.2, 0.1.103, 0.1.104].
  * **CRDTs (Conflict-Free Replicated Data Types):** Special data structures (like counters or sets) mathematically designed to merge concurrent updates automatically without losing data [0.1.108, 0.1.109, 0.1.110].
  * **Custom merge logic:** Let application code or the user resolve conflicts on read or write [0.1.107].

---

## 4. Leaderless Replication (Dynamo-Style)

*Used by: **Amazon DynamoDB**, **Apache Cassandra**, **Riak*** [0.1.2, 0.1.112, 0.1.298]

* **How it works:** There is no leader [0.1.2, 0.1.112]. The client sends writes to multiple replicas in parallel and reads from multiple replicas in parallel, using version numbers (or version vectors) to figure out which response is newest [0.1.2, 0.1.133, 0.1.135, 0.1.385].
* **Quorum Reads & Writes ($W + R > N$):**
  * **$N$** = Total number of replicas (usually `3`) [0.1.2, 0.1.114, 0.1.392].
  * **$W$** = Number of replicas that must confirm a write [0.1.2, 0.1.114, 0.1.389].
  * **$R$** = Number of replicas queried during a read [0.1.2, 0.1.115, 0.1.390].
  * As long as **$W + R > N$** (e.g., $N=3, W=2, R=2$), the read set and write set are guaranteed to overlap by at least one node, ensuring you get the latest value [0.1.116, 0.1.118, 0.1.119, 0.1.393, 0.1.395, 0.1.396].
* **Healing Stale Nodes:**
  * **Read Repair:** When a client reads from multiple nodes and spots an outdated value, it writes the newer value back to the stale node [0.1.121].
  * **Anti-Entropy:** A background process continuously compares data across replicas and copies missing updates [0.1.122].
* **Sloppy Quorums & Hinted Handoff:** During a network partition, if unreachable nodes prevent reaching $W$, some systems accept writes on healthy temporary nodes outside the normal $N$ set (**sloppy quorum**) and push them back once the network heals (**hinted handoff**) [0.1.124, 0.1.125, 0.1.126]. This keeps writes available, though $W + R > N$ temporarily stops guaranteeing fresh reads [0.1.127, 0.1.128].

---

## 🎯 Key Interview Questions & Answers

**1. Your social media app uses 1 primary DB and 5 read replicas. Users complain that right after posting a comment, it disappears on refresh. How do you fix it?**
> Implement **read-your-writes consistency** [0.1.2, 0.1.74]. Either route the user's reads to the primary DB for a short window after they write, or track the logical timestamp (LSN) of their write and only read from replicas caught up to at least that timestamp [0.1.78, 0.1.79].

**2. When would I choose Leaderless (Cassandra) over Single-Leader (PostgreSQL)?**
> When you need **extreme write availability** across multiple data centers and can tolerate eventual consistency [0.1.128, 0.1.403, 0.1.407]. Because there's no leader, there is zero failover downtime when a node dies [0.1.387].

**3. If $N = 3$, $W = 2$, $R = 2$, what happens if one node goes down?**
> The system stays **100% available** for both reads and writes because the remaining 2 healthy nodes are still enough to satisfy both $W=2$ and $R=2$ [0.1.120, 0.1.387, 0.1.393].

---

## 📺 Watchlist / Resources to Revisit
* [Replication in Distributed Data Systems | Chapter 5 – Last Minute Lecture](https://www.youtube.com/watch?v=pGR42I_pY6c) *(16-min visual summary of all 3 replication models & quorums)* [0.1.1]
* [Replication - DDIA Book Review – Kunal Cholera](https://www.youtube.com/watch?v=8-dJt2t1vH4) *(18-min slide walkthrough focused on interview takeaways)* [0.1.153]
* [DDIA Chapter 5: Replication Short Summary](https://www.youtube.com/watch?v=NO8dNQZ2mao) *(Quick animated breakdown of leaderless replication & $W + R > N$)* [0.1.328]


https://youtu.be/NO8dNQZ2mao?is=ssSu87dvElie-4Oj
