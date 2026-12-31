---
title: "Distributed Locks - Real-world Use Cases"
description: "Comprehensive engineering guide to Distributed Locks - Real-world Use Cases covering architecture, implementation, and best practices."
slug: "distributed-locks---real-world-use-cases"
category: "system-design"
tags:
  - "system-design"
  - "distributed-locks"
  - "real-world-use-cases"
difficulty: "Intermediate"
readingTime: "5 min read"
published: "2026-12-31"
updated: "2026-12-31"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-31T14:17:02Z"
version: "1.0"
---

## TL;DR
Distributed locks provide mutual exclusion across distributed service instances to prevent race conditions in shared resource access. By enforcing serialization at the infrastructure level, they ensure data consistency and prevent "split-brain" operations in systems where local mutexes are insufficient.

## Problem
In a distributed system, horizontal scaling creates a scenario where multiple service nodes attempt to mutate the same shared state (e.g., database rows, cloud resources, or orchestration task queues). Without a distributed locking mechanism:
* **Race Conditions:** Two instances concurrently process a "withdraw funds" transaction, resulting in a negative balance or double-spending.
* **Overlapping Jobs:** Multiple cron-based workers trigger the same report generation, leading to redundant compute cost and potential data corruption.
* **Update Conflicts:** Non-atomic operations result in "Lost Updates," where an older read-modify-write cycle overwrites a newer one.

Without centralized coordination, you are forced to rely on complex optimistic locking (versioning) which, while performant, often leads to high retry rates and developer friction in write-heavy workloads.

## Core Concept
A distributed lock is a synchronization primitive that guarantees:
1. **Mutual Exclusion:** At any given time, only one process can hold the lock.
2. **Deadlock Freedom:** If a process crashes while holding a lock, the lock must eventually be released (TTL/Lease mechanisms).
3. **Fault Tolerance:** As long as a majority of nodes in the coordination service (e.g., etcd, Redis, Zookeeper) are alive, the locking service remains functional.

**Trade-offs:** You must navigate the CAP theorem; most distributed lock implementations prioritize consistency (CP) over availability (AP). Network partitions are the primary enemy, requiring careful implementation of fencing tokens to prevent late-arriving requests from late-delayed nodes.

## How It Works
The lifecycle of a distributed lock involves an atomic `SET` operation with an expiration (TTL) to prevent indefinite blocking in case of node failure.

1. **Acquire:** Client sends a request to the lock manager with a unique `request_id` and a lease duration.
2. **Validate/Persist:** The manager checks if the key exists. If not, it grants the lock.
3. **Execute:** The client performs the guarded operation.
4. **Heartbeat:** If the operation takes longer than the initial TTL, the client must renew the lease.
5. **Release:** The client explicitly deletes the key (only if the `request_id` matches).

```text
[Client A]          [Lock Service (Redis/etcd)]          [Client B]
    |                        |                               |
    |---- SET lock:1 NX EX 10 ->|                               |
    |<- OK (Lock Held)-------|                               |
    |                        |                               |
    | (Perform Task)         |---- SET lock:1 NX EX 10 ----->|
    |                        |<-- (Fail - Key Exists) -------|
    |                        |                               |
    |--- DEL lock:1 (if id match) ->|                               |
```

## Architecture
Distributed locking sits as a sidecar or a thin client library between the Application Layer and the Persistence Layer.
* **Upstream:** Application nodes use a client-side SDK that handles exponential backoff and retry logic.
* **Lock Manager:** Typically an external, high-availability cluster (Redis with Redlock, Zookeeper ephemeral nodes, or etcd leases).
* **Downstream:** The protected resource, such as a legacy RDBMS that lacks row-level row-locking capabilities or an external API that does not support idempotency.

**Failure Domains:** If the locking service resides in the same failure domain as the application, a regional network failure will kill both. Always isolate the lock manager into a separate, highly available, multi-region cluster.

## Example
This implementation uses the `ioredis` library with a Lua script to ensure atomicity. Lua is essential here because `GET` followed by `DEL` is not atomic and allows for a race condition where a client deletes a lock acquired by another client after the TTL expired.

```typescript
import Redis from 'ioredis';
import { v4 as uuidv4 } from 'uuid';

const redis = new Redis();

async function executeWithLock<T>(
  lockKey: string,
  ttlMs: number,
  task: () => Promise<T>
): Promise<T | null> {
  const requestId = uuidv4();
  
  // Attempt to acquire lock using SET ... NX (Not eXists)
  const acquired = await redis.set(lockKey, requestId, 'PX', ttlMs, 'NX');

  if (!acquired) {
    throw new Error('Could not acquire lock: Resource busy');
  }

  try {
    return await task();
  } finally {
    // Lua script to ensure we only delete OUR lock, not one acquired after our TTL expired
    const script = `
      if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
      else
        return 0
      end
    `;
    await redis.eval(script, 1, lockKey, requestId);
  }
}
```

## Common Pitfalls
1. **Clock Skew:** Never use time-based locks (checking system time) for expiration. Always rely on the centralized clock of the lock provider (e.g., Redis `PEXPIRE`).
2. **Ignoring Fencing Tokens:** Even with a lock, a process might be delayed (GC pause) and complete its write *after* the lock has expired and been acquired by another node. Use a fencing token (a monotonic counter) to reject writes from stale lock holders.
3. **Locking Too Coarsely:** Locking the entire user database table instead of a specific user ID creates a massive performance bottleneck. Scope locks as granularly as possible.
4. **Insufficient TTL:** If your TTL is shorter than your max job execution time, you will encounter the "lock-stealing" problem. Always implement heartbeat mechanisms for long-running processes.

## Interview Questions
**Q1: How do you prevent a process that was paused by a Garbage Collection (GC) cycle from overwriting data after its distributed lock has expired?**
*Answer:* Implement fencing tokens. The lock manager should provide a monotonically increasing sequence number (the fencing token). The downstream storage should store the latest token it has seen; if it receives a write request with a lower token than the current one, it rejects the request as stale.

**Q2: What are the risks of using a single-node Redis instance for distributed locking in a production environment?**
*Answer:* It creates a single point of failure (SPOF). If the Redis node goes down, the entire system might halt or experience widespread data corruption if failover is not handled correctly. Use a clustered, high-availability configuration (like Redis Sentinel or etcd) where a quorum is required for consensus.

## Further Reading
* [Distributed Systems: For Fun and Profit](http://book.mixu.net/) – Essential reading on consensus and coordination.
* [Martin Kleppmann’s "How to do distributed locking"](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) – The definitive critique on why distributed locking is dangerous and how to do it correctly.
* [The etcd Lease API Documentation](https://etcd.io/docs/v3.5/learning/api/) – Insight into how etcd handles distributed synchronization through leases.
