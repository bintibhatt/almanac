---
title: "Distributed Locks - Best Practices"
description: "Comprehensive engineering guide to Distributed Locks - Best Practices covering architecture, implementation, and best practices."
slug: "distributed-locks---best-practices"
category: "system-design"
tags:
  - "system-design"
  - "distributed-locks"
  - "best-practices"
difficulty: "Intermediate"
readingTime: "5 min read"
published: "2026-12-27"
updated: "2026-12-27"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-27T13:00:22Z"
version: "1.0"
---

## TL;DR
Distributed locks provide mutual exclusion across independent processes to prevent race conditions in shared resource access. In production, they mitigate consistency anomalies at scale by ensuring linearized execution, provided the implementation accounts for network partitions and clock drift.

## Problem
In a distributed system, horizontal scaling introduces the classic "split-brain" or "double-spend" problem. When multiple service instances concurrently modify shared state—such as a database record, a file in S3, or a task queue entry—local synchronization primitives (like `java.util.concurrent.locks.ReentrantLock`) are insufficient because they only operate within the memory space of a single JVM or container.

Without a distributed locking mechanism:
*   **Race Conditions:** Two instances read the same resource state, perform different local calculations, and both write back, leading to "lost updates."
*   **Resource Exhaustion:** Duplicate background jobs or cron tasks trigger simultaneously, overwhelming downstream dependencies.
*   **Partial Failure Anomalies:** If an instance crashes after acquiring a resource but before releasing it, the resource becomes permanently orphaned, necessitating manual intervention or complex garbage collection.

## Core Concept
A distributed lock is a coordination service that exposes two fundamental primitives: `acquire(lock_key, ttl)` and `release(lock_key)`. To be robust, these primitives must adhere to the following invariants:
1.  **Mutual Exclusion:** At any given time, only one client can hold the lock.
2.  **Liveness (Deadlock Freedom):** Even if the client holding the lock crashes, the lock must eventually be released (achieved via TTL or lease-based expiry).
3.  **Fencing:** To handle delayed processes (zombie clients), the lock must provide a **fencing token** (a monotonically increasing version number) that storage backends can use to reject late-arriving writes.

## How It Works
The standard pattern involves an external coordination store (e.g., etcd, Redis, or ZooKeeper). 

1.  **Ingress:** A service requests an exclusive lock with a specific resource ID and a Time-To-Live (TTL).
2.  **Atomic Operation:** The store performs a `SET resource_id unique_id NX PX ttl` (Redis) or creates an ephemeral node (ZooKeeper).
3.  **Heartbeating:** If the task exceeds the initial TTL, the client must heartbeat (extend the TTL) to prevent premature expiration.
4.  **Resolution:** Upon completion, the client issues a `DELETE` (or compare-and-delete) command to release the lock.

### Data Flow Diagram
```text
[Client A]      [Lock Store]      [Client B]
    |               |                 |
    |--LOCK REQ---> |                 |
    |  (key, TTL)   |                 |
    |               |--ACK (success)--|
    |               |                 |--LOCK REQ--> (Blocked)
    | <---HOLD -----|                 |
    | (Fencing Token)                 |
    |               |                 |
    |--TASK EXEC----|                 |
    |               |                 |
    |--RELEASE----->|                 |
    |               |---NOTIFY--------|
    |               |                 |--ACQUIRE--> (Success)
```

## Architecture
Distributed lock services should be treated as high-availability infrastructure.
*   **Placement:** The lock store must exist in the same network topology as the services to minimize latency, but in a separate failure domain (or a highly replicated cluster).
*   **Storage Backend:** Use CP systems (Consistency/Partition-tolerance from the CAP theorem). etcd and ZooKeeper are preferred over Redis for critical locks because they provide strong consistency guarantees and session-based lifecycle management. Redis is viable for non-critical performance optimizations but requires Redlock (which has documented safety concerns under clock drift) for strict correctness.
*   **Isolation:** Use a dedicated lock cluster separate from operational databases to ensure that lock contention does not impact general query performance.

## Example
This example uses a common pattern with a Redis-based approach, demonstrating the "Compare-and-Delete" pattern to prevent accidental release of locks held by other instances (e.g., after a GC pause).

```go
// Simplified Redlock-style logic in Go
func AcquireLock(ctx context.Context, client *redis.Client, key string, requestId string, ttl time.Duration) bool {
    // NX: Set if not exists, PX: Expiration in milliseconds
    success, err := client.SetNX(ctx, key, requestId, ttl).Result()
    return err == nil && success
}

func ReleaseLock(ctx context.Context, client *redis.Client, key string, requestId string) error {
    // Lua script ensures atomicity: check if the value matches before deleting
    script := `
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
    `
    result, err := client.Eval(ctx, script, []string{key}, requestId).Result()
    if err != nil {
        return err
    }
    if result.(int64) == 0 {
        return fmt.Errorf("lock expired or held by another process")
    }
    return nil
}
```

## Common Pitfalls
1.  **Fencing Tokens:** Failing to check the fencing token at the data store. If a process experiences a GC pause longer than the lock TTL, it might resume and attempt a write after the lock has been acquired by another process.
    *   *Mitigation:* Always pass a monotonically increasing version number with every write to the storage layer and reject writes with lower versions.
2.  **Clock Drift:** Relying on system clocks for lock expiry in distributed systems.
    *   *Mitigation:* Use relative TTLs (timeouts) provided by the coordination service rather than absolute timestamps.
3.  **Over-Locking:** Using distributed locks to synchronize high-throughput operations, creating a performance bottleneck.
    *   *Mitigation:* Use locks only for critical state changes; prefer optimistic concurrency control (version checks) or atomic operations (e.g., `UPDATE ... WHERE version = N`) for general data consistency.

## Interview Questions
1.  **"How does an etcd ephemeral node differ from a Redis SETNX lock regarding failure detection?"**
    *   *Answer:* etcd uses persistent TCP sessions; if the client crashes, the session times out, and the server automatically deletes the ephemeral node. Redis requires the client to explicitly renew the lease, which is more prone to issues if the client fails to heartbeat.
2.  **"Explain why a simple `SETNX` lock is insufficient for high-concurrency systems using databases."**
    *   *Answer:* It fails to solve the "delayed process" problem. A process that hangs can hold a lock, lose it to another process, and then finish its task, potentially overwriting data committed by the new lock holder. Fencing tokens are required to reject these stale writes.

## Further Reading
1.  **Martin Kleppmann:** *How to do distributed locking* (Analysis of Redlock safety).
2.  **Google Chubby:** *The Chubby lock service for loosely-coupled distributed systems* (Foundational paper on lock service design).
3.  **etcd Documentation:** *Distributed locks with etcd* (Official reference for lease-based locking).
