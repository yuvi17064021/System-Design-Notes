# Chapter 3: Storage and Retrieval

> **Core Takeaway:** It all comes down to the **read vs. write trade-off**. Adding an index makes reads much faster, but every single index slows down writes because the database has to update the index every time data changes. 

Databases generally solve this using two main storage engine families: **Log-Structured** and **Page-Oriented**.

---

## 1. Log-Structured Storage (Append-Only Logs & LSM-Trees)

* **How it works:** New writes are simply appended sequentially to the end of a log file ($O(1)$ fast writes). To keep the disk from filling up forever, old log segments are merged and compacted in the background.
* **LSM-Trees & SSTables:** Instead of messy, unsorted logs, modern log-structured DBs (like **RocksDB**, **Cassandra**, and **DynamoDB**) sort incoming writes in memory first using a **MemTable** (usually a Red-Black or AVL tree). Once the MemTable gets full, it flushes to disk as an immutable **Sorted String Table (SSTable)**.
* **Read Optimizations:** Since a key might be scattered across multiple SSTable segments on disk, a read checks the MemTable first, then scans SSTables from newest to oldest. To avoid slow disk lookups, they rely on:
  * **Bloom filters:** Quickly tells the DB if a key *definitely doesn't exist* so it doesn't waste time touching the disk.
  * **Sparse indexes:** Since SSTables are already sorted on disk, the DB only needs to keep a few key offsets in memory and scan between them.

---

## 2. Page-Oriented Storage (B-Trees)

* **How it works:** Used by almost all traditional relational DBs (**PostgreSQL**, **MySQL/InnoDB**). B-Trees break the disk down into fixed-size pages/blocks (usually **4 KB to 16 KB**) and overwrite data directly in place.
* **Reliability via WAL:** Overwriting pages in place is risky—if the server crashes mid-write, data gets corrupted. To stay safe, B-Trees write every change to an append-only **Write-Ahead Log (WAL)** before touching the actual tree pages on disk.
* **Why they stay fast:** Because B-Trees have a high branching factor, they stay very shallow. A 4-level B-Tree with 4 KB pages and a branching factor of 500 can hold up to **256 TB** of data and still find any record in just **3–4 disk lookups**.

---

## ⚔️ Trade-offs: LSM-Trees vs. B-Trees

*Quick mental model for interviews when explaining why I'd pick Cassandra/DynamoDB over Postgres (or vice versa):*

| Feature | LSM-Trees (Log-Structured) | B-Trees (Page-Oriented) |
| :--- | :--- | :--- |
| **Write Speed** | **Faster.** Sequential disk writes to WAL + in-memory MemTable. | **Slower.** Random disk I/O to find and overwrite pages in place + WAL. |
| **Read Speed** | **Slower.** Might have to check MemTable + multiple SSTable levels. | **Faster & Predictable.** Every key lives in one exact spot in the tree. |
| **Write Amplification** | Lower on the initial write, though background compaction rewrites data later. | **Higher.** Updating just a few bytes means rewriting an entire 4 KB+ page. |
| **Space / Fragmentation** | **More compact.** Background compaction cleans up dead/overwritten keys. | **More fragmented.** Partially empty pages leave unused gaps on disk. |
| **Best For** | **Write-heavy workloads** (event logs, IoT metrics, chat history, time-series). | **Read-heavy workloads**, strong transactional locking, predictable latency. |

---

## 3. OLTP vs. OLAP & Column-Oriented Storage

* **OLTP (Online Transaction Processing):** User-facing apps (e.g., placing an order). Usually looks up or updates a small number of rows by key. Uses **row-oriented storage** (B-Trees or LSM-Trees).
* **OLAP (Online Analytical Processing):** Business intelligence and data warehouses (e.g., *"calculate total revenue across 100 million orders"*). Scans millions of rows, but usually only cares about 2 or 3 columns.
* **Column-Oriented Storage:** Instead of keeping all values of a row together, column stores (**Parquet**, **Snowflake**, **ClickHouse**) save all values of each column in separate files. Analytics queries only read the exact columns they need from disk, and similar values sitting next to each other allow for massive compression (like **run-length encoding**).

---

## 🎯 Key Interview Questions & Answers

**1. Why are LSM-Trees faster for writes than B-Trees?**
> LSM-Trees turn writes into sequential append-only operations (writing to a WAL and an in-memory MemTable). B-Trees have to do random disk I/O to locate existing pages and overwrite them in place, which also causes higher write amplification.

**2. What is a Bloom Filter, and how does it help an LSM-Tree?**
> It's a memory-efficient probabilistic data structure that tells you if a key *definitely does not* exist in an SSTable (or *might* exist). It saves the database from doing expensive, useless disk reads for missing keys.

**3. Why shouldn't I run heavy analytics queries directly on a production PostgreSQL database?**
> Postgres uses row-oriented OLTP storage. Even if an analytics query only needs to aggregate 2 columns, Postgres still has to load the entire rows from disk into memory—which eats up disk I/O and slows down live user traffic.

---

## 📺 Watchlist / Resources to Revisit
* [ ] *Add B-Tree vs. LSM-Tree visualizer / walkthrough link*
* [ ] *Add Column-Oriented Storage / Parquet deep-dive link*

https://youtu.be/lddmILY-UYQ?is=4oRoT4gUATSgrx5K


https://youtu.be/XS7EGm-15Cg?is=Q05ro8UrYxHEKCdV
