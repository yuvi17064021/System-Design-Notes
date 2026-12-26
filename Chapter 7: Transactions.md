# Chapter 7: Transactions

> **Core Takeaway:** A transaction bundles several reads and writes into a single logical unit that either succeeds completely (**commit**) or fails completely (**abort/rollback**). In system design interviews, this is the main toolkit for answering *"How do I stop two users from booking the last seat or ticket at the exact same millisecond?"*

---

## 1. What ACID Actually Means

* **Atomicity (All-or-Nothing):** If a transaction crashes halfway through, all changes made so far are undone (rolled back) so the DB is never left in a half-updated state.
* **Consistency (Application Invariants):** Data rules stay valid (e.g., total money across two accounts remains equal before and after a transfer). *Note: This depends on your application logic, not just the database.*
* **Isolation (Concurrency Control):** Concurrent transactions don't step on each other's toes. True isolation is slow, so databases offer weaker isolation levels as a trade-off.
* **Durability (Persistence):** Once a transaction commits, its data survives power loss or crashes (via Write-Ahead Logs on disk and replication).

---

## 2. Weak Isolation Levels & Concurrency Bugs

Most databases default to weaker isolation levels because strict isolation hurts throughput. These are the main concurrency bugs and how to prevent them:

| Concurrency Bug | What Goes Wrong | How to Prevent It |
| :--- | :--- | :--- |
| **Dirty Read** | Transaction A reads uncommitted data written by Transaction B (which might still abort). | **Read Committed** (default in Postgres/Oracle). Readers only see committed data. |
| **Dirty Write** | Transaction A overwrites an uncommitted value written by Transaction B. | **Read Committed** (via row-level write locks). |
| **Read Skew (Non-Repeatable Read)** | User checks two accounts (`$500` each) while a `$100` transfer happens mid-read, seeing `$500` and `$400` (`$900` total instead of `$1,000`). | **Snapshot Isolation / Repeatable Read** using **MVCC** (Multi-Version Concurrency Control—readers see a consistent snapshot from when their transaction started). |
| **Lost Update** | Two users read a counter (`10`), both add `1`, and both write `11` instead of `12`. | Atomic operations (`UPDATE counters SET val = val + 1`), explicit row locks (`SELECT ... FOR UPDATE`), or Compare-And-Set (`WHERE val = 10`). |
| **Write Skew** | Two doctors on call simultaneously click *"go off duty"* because both see `2 doctors on call >= 2`, leaving `0` doctors on call. | **Serializable** isolation, or explicitly locking the queried rows (`SELECT ... FOR UPDATE`). |
| **Phantom Read** | A write in one transaction changes the result of a search query in another (e.g., booking a meeting room where zero overlapping bookings existed a millisecond ago). | **Serializable** isolation (or materializing conflicts into a lockable table of time slots). |

---

## 3. How Databases Achieve True Serializability

**Serializable** is the strongest isolation level—it guarantees that even when transactions run in parallel, the final outcome is identical to running them sequentially one by one. Databases implement this in three ways:

1. **Actual Serial Execution:** Run every transaction one at a time on a single CPU thread (used by **Redis** and **VoltDB**). Only fast when transactions are tiny and the entire dataset fits in RAM.
2. **Two-Phase Locking (2PL):** Readers block writers, and writers block both readers and writers (classic SQL Server / MySQL approach). Strong guarantees, but terrible latency under high contention and prone to deadlocks.
3. **Serializable Snapshot Isolation (SSI):** Used by modern **PostgreSQL** (`SERIALIZABLE` mode). Transactions run optimistically without blocking using MVCC snapshots; right before committing, the DB checks if any data the transaction read was modified concurrently—aborting and retrying if a conflict occurred.

---

## 🎯 Key Interview Questions & Answers

**1. I'm building a ticket booking system (like Ticketmaster). Two users click "Buy" on the last seat at the exact same millisecond. How do I prevent double booking?**
> Use a database transaction with pessimistic row-level locking via `SELECT ... FOR UPDATE`, or an optimistic Compare-And-Set query:
> ```sql
> UPDATE seats SET status = 'booked' WHERE seat_id = 42 AND status = 'available';
> ```
> Then check that `affected_rows == 1`.

**2. What's the difference between Pessimistic Locking (`SELECT FOR UPDATE`) and Optimistic Concurrency Control (version numbers/CAS)?**
> **Pessimistic locking** blocks other threads up front—best when contention is high so you avoid wasted work and endless retries. **Optimistic concurrency** lets transactions run without locks and fails on commit if the version changed—best when conflicts are rare.

**3. Why does PostgreSQL's default `Read Committed` isolation fail on read-modify-write cycles like incrementing a counter?**
> Because two concurrent transactions can both read the exact same committed value before either writes, causing one update to overwrite the other (**lost update**).

---

## 📺 Watchlist / Resources to Revisit
* [ ] *Transactions & ACID Guarantees | Chapter 7 – Last Minute Lecture (16-min breakdown of ACID, Read Committed, Snapshot Isolation & concurrency bugs)*
* [ ] *Transactions, ACID, and Isolation levels | DDIA Chapter 7 – Ben Dicken (Deep-dive SQL examples of dirty reads, write skew & SSI)*
* [ ] *Transactions - DDIA Book Review – Kunal Cholera (15-min interview recap of every isolation level)*
