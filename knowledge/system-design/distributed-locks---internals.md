---
title: "Distributed Locks - Internals"
description: "Comprehensive engineering guide to Distributed Locks - Internals covering architecture, implementation, and best practices."
slug: "distributed-locks---internals"
category: "system-design"
tags:
  - "system-design"
  - "distributed-locks"
  - "internals"
difficulty: "Intermediate"
readingTime: "6 min read"
published: "2026-12-25"
updated: "2026-12-25"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-25T13:31:02Z"
version: "1.0"
---

## TL;DR
Distributed locks provide mutual exclusion across independent processes in a cluster by leveraging consensus protocols (e.g., Raft, Paxos) or atomic primitives in shared state stores (e.g., Redis `SET NX`). They are critical for preventing race conditions in distributed systems where local locking mechanisms are insufficient to maintain state consistency across horizontally scaled nodes.

## Problem
In a monolithic application, `synchronized` blocks or OS-level mutexes suffice for thread safety. In distributed systems, these mechanisms fail because the state is fragmented across nodes. Without distributed locks, engineers encounter:
*   **Double Execution:** Two instances of a cron job or background task processing the same payment or user record simultaneously.
*   **Split-Brain Scenarios:** Concurrent writes to shared resources (e.g., file systems, database rows) resulting in data corruption or partial updates.
*   **Thundering Herds:** Multiple nodes attempting to update a shared cache or state simultaneously upon a system restart, leading to cascading failures.

Standard database transactions often cannot solve this if the logic involves external side effects (e.g., calling a third-party API) or spans multiple microservices where transactional isolation cannot be extended.

## Core Concept
A distributed lock is essentially a distributed state machine that tracks ownership. Key invariants include:
*   **Mutual Exclusion:** Only one client can hold the lock at any given time.
*   **Deadlock Prevention:** The lock must eventually be released, usually through TTLs (Time-To-Live) or heartbeats (fencing tokens).
*   **Fault Tolerance:** The lock manager itself must be highly available; the loss of a node in the lock cluster should not result in lost lock state or inconsistent views.
*   **Liveness:** The system must guarantee that locks are eventually obtainable, even if the node that previously held the lock crashes.

## How It Works
The lifecycle of a distributed lock involves four distinct phases: Request, Acquire, Maintain, and Release.

1.  **Request:** A client issues an atomic operation to the coordination service (e.g., Redis, etcd, ZooKeeper).
2.  **Acquire:** The service evaluates the state. If the key is absent or expired, the service atomically sets the lock holder's identifier.
3.  **Maintain:** The holder sends periodic heartbeats or extends the TTL to prevent the lock from expiring while work is still in progress.
4.  **Release:** Upon task completion, the client issues an atomic delete (usually guarded by the holder's unique token to prevent deleting a lock acquired by someone else after an unexpected timeout).

### Data Flow Diagram
```text
[Node A] --(1. Acquire Lock (ID=X))--> [Coordination Service (etcd/Redis)]
                                            |
[Node B] --(Wait/Retry)---------------------+
                                            |
[Node A] --(2. Process Task)----------------+
                                            |
[Node A] --(3. Heartbeat/Extend TTL)--------+
                                            |
[Node A] --(4. Release Lock (ID=X))---------+
```

## Architecture
In production, distributed locks sit between the application layer and the persistence layer.
*   **Boundary Isolation:** The lock service should be distinct from the application database. Using the same database for locks and business logic risks resource exhaustion (e.g., long-running tasks holding locks causing connection pool starvation).
*   **Failure Domains:** If using Redis, utilize a Redlock implementation (or a single-instance pattern if strictly consistent replication is guaranteed) across multiple nodes. If using etcd/ZooKeeper, take advantage of their inherent consensus-backed linearizability.
*   **Fencing Tokens:** In systems where the lock holder might experience long garbage collection (GC) pauses, use **fencing tokens** (monotonic counters). Any downstream storage should reject writes if the provided fencing token is smaller than the last successful write's token.

## Example
This example uses a common pattern with Redis, demonstrating the "atomic set with TTL and unique identifier" approach.

```go
package locks

import (
	"context"
	"errors"
	"github.com/go-redis/redis/v8"
	"time"
)

type DistributedLock struct {
	client *redis.Client
	key    string
	val    string // Unique identifier for this request
	ttl    time.Duration
}

// Acquire attempts to set the key only if it does not exist (NX).
func (l *DistributedLock) Acquire(ctx context.Context) (bool, error) {
	// SET key value NX PX ttl: Atomic set-if-not-exists with expiration
	return l.client.SetNX(ctx, l.key, l.val, l.ttl).Result()
}

// Release deletes the key only if the value matches the current holder.
// This prevents one process from deleting a lock that has expired and been acquired by another.
func (l *DistributedLock) Release(ctx context.Context) error {
	script := `
		if redis.call("get", KEYS[1]) == ARGV[1] then
			return redis.call("del", KEYS[1])
		else
			return 0
		end
	`
	result, err := l.client.Eval(ctx, script, []string{l.key}, l.val).Result()
	if err != nil {
		return err
	}
	if result.(int64) == 0 {
		return errors.New("lock lost or already released")
	}
	return nil
}
```

## Common Pitfalls
1.  **Clock Skew & Expiration:** Relying on system time across machines to determine lock expiry is dangerous. Always use duration-based TTLs provided by the locking service.
2.  **Long GC Pauses:** A process may hold a lock, freeze for 10s due to GC, and have its lock expire. It then resumes, assuming it still holds the lock. **Mitigation:** Always use fencing tokens to validate lock state before performing side effects.
3.  **Ignoring Network Partitions:** In a partitioned network, a client might believe it has released a lock, but the message never reaches the lock coordinator. **Mitigation:** Use established consensus-based stores (etcd/Zookeeper) rather than simple Redis clusters if strict correctness is required.
4.  **Lock Starvation:** High-contention environments with infinite retry loops can cause CPU spikes. **Mitigation:** Always implement exponential backoff and jitter on retry loops.

## Interview Questions
1.  **Q: How does a distributed lock differ from a database transaction?**
    *   *Model Answer:* A database transaction is typically bound to a single ACID-compliant store and handles partial failures via rollback. A distributed lock is a coordination primitive that often manages resources *outside* of a single database transaction, providing a synchronization barrier for arbitrary code execution.
2.  **Q: Explain why `SET NX` in Redis is not sufficient for a production-grade distributed lock if nodes can crash.**
    *   *Model Answer:* `SET NX` by itself doesn't account for network partitions or partial cluster failures. Without a consensus protocol (like Raft, used in Redlock or etcd), a master-slave replication lag in Redis could allow a client to acquire a lock that was supposedly just released, leading to race conditions.
3.  **Q: What is a fencing token and why is it necessary?**
    *   *Model Answer:* A fencing token is a monotonic number incremented every time a lock is acquired. It prevents the "delayed process" problem, where a process wakes up from a pause and attempts to write to a resource after its lock has expired and been granted to someone else.

## Further Reading
*   *Designing Data-Intensive Applications* by Martin Kleppmann (Chapter 8: The Trouble with Distributed Systems).
*   *The Chubby lock service for loosely-coupled distributed systems* (Google OSDI Paper).
*   *Redis Distributed Locks (Redlock)* Official Documentation.
*   *Etcd Concurrency Package* (Go reference implementation for distributed locking).
