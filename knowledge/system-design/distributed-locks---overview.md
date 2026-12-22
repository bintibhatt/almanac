---
title: "Distributed Locks - Overview"
description: "Comprehensive engineering guide to Distributed Locks - Overview covering architecture, implementation, and best practices."
slug: "distributed-locks---overview"
category: "system-design"
tags:
  - "system-design"
  - "distributed-locks"
  - "overview"
difficulty: "Intermediate"
readingTime: "5 min read"
published: "2026-12-22"
updated: "2026-12-22"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-22T13:51:11Z"
version: "1.0"
---

## TL;DR
Distributed locks are coordination mechanisms used to enforce mutual exclusion across multiple independent nodes in a distributed system, preventing race conditions during concurrent access to shared resources. They are essential for maintaining data consistency in scenarios like job scheduling, distributed transactions, and stateful service migrations where atomic operations cannot be guaranteed by a single database instance.

## Problem
In a single-process application, memory-resident mutexes provide reliable mutual exclusion. In a distributed architecture, these primitives fail because they are scoped to a local machine. Without distributed locking, systems face critical failure modes:
- **Double Execution:** Two instances of a cron job processing the same task, resulting in duplicate billing or incorrect state.
- **Lost Updates:** Concurrent write operations to a shared resource (e.g., a non-atomic file system or cache) where the final state depends on the interleaving of operations.
- **Cache Stampedes:** Multiple nodes detecting cache expiration simultaneously and overwhelming the backend data store to recompute the same value.
- **Split-Brain Scenarios:** Multiple nodes believing they are the "leader" in a partition-tolerant system, leading to conflicting writes or inconsistent configuration states.

## Core Concept
A distributed lock is a mechanism that requires nodes to agree on the ownership of a resource. To be considered robust, a distributed lock must satisfy four invariants:
1. **Mutual Exclusion:** At any given time, only one client can hold the lock.
2. **Deadlock-Free:** The system must guarantee that locks are eventually released, even if a client crashes (usually via TTL/leases).
3. **Fault Tolerance:** If a subset of nodes in the coordination service (e.g., Redis, Etcd, ZooKeeper) fails, the lock remains available.
4. **Fencing Tokens:** A monotonic counter incremented by the lock service upon every acquisition to prevent delayed network packets from allowing a "zombie" process to execute operations after its lock has expired.

## How It Works
The lifecycle of a distributed lock involves discovery, acquisition, extension, and release.

1. **Discovery:** The client connects to the coordination service endpoint.
2. **Acquisition:** The client attempts to create an atomic entry (key-value pair) with a unique identifier and a TTL (Time-to-Live).
3. **Heartbeat:** If the task exceeds the initial TTL, the client must periodically refresh the lock to prevent expiration.
4. **Release:** The client explicitly deletes the key or allows it to expire.

```text
[Client A]          [Lock Service]          [Client B]
    |                     |                     |
    |---- Acquire(key) -->|                     |
    |                     |-- (Atomic Success)  |
    |<-- Lock Granted ----|                     |
    |                     |                     |
    |                     |--- Acquire(key) --->| (Denied/Wait)
    |--- Process Task --->|                     |
    |                     |                     |
    |------ Release ----->|                     |
    |                     |-- Key Removed       |
    |                     |<--- Acquire(key) ---|
    |                     |--- Lock Granted --->|
```

## Architecture
Distributed locks typically act as a sidecar or a client-side dependency within the application layer. The coordination service sits outside the critical path of the primary data store but inside the path of the orchestrator.

- **Interaction Layer:** Services call the Lock API before touching shared state (databases, file systems).
- **Failure Domains:** The coordination service should be geographically or rack-aware. If the lock service is down, the system should fail closed (deny access) to preserve data integrity, rather than failing open (granting access without a lock).
- **Performance Trade-off:** Increasing the number of nodes in the coordination cluster improves fault tolerance but increases latency due to quorum consensus (e.g., Raft/Paxos overhead).

## Example
This implementation uses the `redlock` pattern logic in Go. Note the use of a context for timeout control and the critical requirement of unique IDs to ensure that a client only releases the lock it actually owns.

```go
package distributed

import (
	"context"
	"github.com/go-redis/redis/v8"
	"time"
	"github.com/google/uuid"
)

type LockManager struct {
	client *redis.Client
}

func (m *LockManager) AcquireLock(ctx context.Context, key string, ttl time.Duration) (string, error) {
	// Unique ID ensures we don't accidentally release a lock acquired by someone else
	// if our process hangs and the lock expires.
	token := uuid.New().String()
	
	// NX: Only set if not exists, PX: TTL in milliseconds
	success, err := m.client.SetNX(ctx, key, token, ttl).Result()
	if err != nil || !success {
		return "", err
	}
	return token, nil
}

func (m *LockManager) ReleaseLock(ctx context.Context, key string, token string) error {
	// Lua script ensures atomicity: Check value matches before deleting.
	script := `
		if redis.call("get", KEYS[1]) == ARGV[1] then
			return redis.call("del", KEYS[1])
		else
			return 0
		end
	`
	return m.client.Eval(ctx, script, []string{key}, token).Err()
}
```

## Common Pitfalls
1. **Clock Drift:** Relying on system wall-clock time for lock expiration is dangerous. Use monotonic timers or lease-based TTLs managed by the lock provider.
2. **Insufficient TTL:** Setting a TTL shorter than the worst-case execution time of your protected process leads to race conditions where the process still runs while the lock is released. **Mitigation:** Use a "watchdog" goroutine that extends the TTL while the process is still running.
3. **Ignoring Network Partitions:** A process might think it has the lock, but a partition has occurred, and the lock service has already handed the lock to another node. **Mitigation:** Always use **Fencing Tokens** (a strictly increasing version number) when communicating with your primary data store to reject writes from clients with stale tokens.

## Interview Questions
**Q: How does a distributed lock differ from a traditional database transaction?**
A: A database transaction handles consistency within the scope of that specific database engine using row/table locks. A distributed lock coordinates access across heterogeneous systems (e.g., locking an S3 bucket write while updating a SQL row). Distributed locks lack the ACID rollback capabilities of database transactions.

**Q: If your lock service (e.g., Redis) restarts, you lose all locks. How do you design for this?**
A: Use a persistence-aware service like Etcd or ZooKeeper, which uses Raft/Zab consensus protocols to replicate state across nodes. If using Redis, ensure AOF (Append Only File) persistence is enabled with `fsync always` to minimize window of loss.

## Further Reading
- *Designing Data-Intensive Applications* by Martin Kleppmann (Chapter 8: The Trouble with Distributed Systems).
- [The Chubby lock service for loosely-coupled distributed systems](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/) (Google).
- [Etcd: Distributed reliable key-value store](https://etcd.io/docs/).
- [Redis Distributed Locks (Redlock Documentation)](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/).
