# Chapter 6: Partitioning (Sharding)

> **Core Takeaway:** While Replication (Chapter 5) makes copies of the same data for fault tolerance, **Partitioning** splits a massive dataset into smaller, independent chunks (shards) so each node only stores and processes a fraction of the data. Most real-world systems combine both: every partition is replicated across multiple nodes.

---

## 1. Key-Range vs. Hash Partitioning

The whole point of partitioning is spreading data and query load evenly across nodes while avoiding **skew** (uneven data distribution) and **hot spots** (one node getting hammered with traffic).

| Strategy | How It Works | Pros | Cons & Trade-offs |
| :--- | :--- | :--- | :--- |
| **Key-Range Partitioning** | Assigns a continuous range of keys to each partition (like encyclopedia volumes: `A–C`, `D–F`). Keys stay sorted inside each partition. | **Fast range queries** (e.g., fetching logs between two timestamps). | **Prone to hot spots.** If the key is a timestamp, 100% of current writes hit today's partition while older ones sit idle. |
| **Hash Partitioning** | Runs each key through a hash function (like MD5 or MurmurHash) and assigns hash ranges to partitions (**Consistent Hashing**). | **Even load distribution.** Similar keys scatter randomly across all nodes, wiping out most hot spots. | **Kills range queries.** Adjacent keys aren't stored together anymore, so a range scan has to hit every partition. |

* **The Celebrity Problem (Hot Keys):** Even with hash partitioning, if a viral celebrity posts something, millions of reads/writes hit that exact same `user_id`, overwhelming one shard.
  * **Fix:** Append a random 2-digit salt (`00–99`) to the hot key on writes (splitting writes across 100 partitions) and query/merge all 100 salted keys on reads.

---

## 2. Partitioning & Secondary Indexes

Sharding by primary key (`user_id`) is straightforward, but things get tricky when users search by a secondary field (like `city = "London"` or `color = "red"`):

* **Local Secondary Indexes (Document-Partitioned):**
  * Each partition keeps its own independent secondary index covering *only* the documents stored on that specific shard.
  * **Trade-off:** **Fast writes** (only update one partition), **slow reads (Scatter/Gather)**—to find all red cars, the DB has to query every partition in parallel and merge the results.
* **Global Secondary Indexes (Term-Partitioned):**
  * The secondary index itself is partitioned across nodes by the indexed term (e.g., all `"red"` car pointers live on Partition 1, `"blue"` on Partition 2).
  * **Trade-off:** **Fast reads** (only query one index partition), **slow/complex writes**—writing one record means updating multiple partitions over the network (usually updated asynchronously, making global indexes eventually consistent).

---

## 3. Rebalancing Partitions (Adding/Removing Nodes)

As data grows or machines die, you need to move shards between nodes without taking the database offline:

* **Never use `hash(key) % N`:** If the node count $N$ changes from `10` to `11`, almost every key's modulo changes, triggering a massive storm of data transfers across the network.
* **Fixed Number of Partitions:** Create way more partitions than nodes up front (e.g., `1,000` partitions across `10` nodes = `100` partitions per node). When adding an 11th node, it simply *"steals"* ~9 whole partitions from each existing node.
* **Dynamic Partitioning:** Automatically splits a partition in half when it crosses a size threshold (e.g., `10 GB`) and merges tiny ones—just like a B-Tree node split.

---

## 4. Request Routing (Service Discovery)

How does a client figure out which node IP holds Partition 42?

1. **Any-node gossip:** Client hits any random node; if that node doesn't own the partition, it forwards the request to the right one.
2. **Routing tier:** A partition-aware load balancer/proxy sits in front and routes requests to the right shard.
3. **Partition-aware client:** The client caches the partition-to-node mapping directly and connects straight to the right node.

*(Under the hood, clusters usually rely on a coordination service like **ZooKeeper** or **etcd** to track partition ownership.)*

---

## 🎯 Key Interview Questions & Answers

**1. You're designing a time-series metrics system (IoT sensors writing data every second). Why is partitioning purely by timestamp a bad idea, and how do you fix it?**
> Pure timestamp range partitioning routes 100% of incoming writes to the single newest partition, creating a massive write hot spot. Fix it by using a compound key `(sensor_id, timestamp)` or hashing `sensor_id` so writes spread evenly across all nodes while still keeping each sensor's timestamps sorted.

**2. In an e-commerce app partitioned by `product_id`, users search by category and price. Would you use a local or global secondary index?**
> If low read latency is critical and slight staleness is acceptable, use a **global secondary index** partitioned by category. If strict read-after-write consistency on product updates is required and the shard count is manageable, use a **local index** with scatter/gather.

**3. Why is `hash(key) % num_servers` an anti-pattern in distributed databases?**
> Adding or removing even a single server changes the modulo output for almost every key, forcing massive amounts of data to be reshuffled across the network.

---

## 📺 Watchlist / Resources to Revisit
* [ ] *Partitioning & Distributed Data Layouts | Chapter 6 – Last Minute Lecture (15-min breakdown of key-range vs. hash, secondary indexes & rebalancing)*
* [ ] *Database Partitioning & Sharding Explained | DDIA Chapter 6 (Visual walkthrough of hot spots & consistent hashing)*
* [ ] *Partitioning - DDIA Book Review – Kunal Cholera (15-min interview takeaways)*
