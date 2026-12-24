---
title: "Distributed Locks - Architecture"
description: "Comprehensive engineering guide to Distributed Locks - Architecture covering architecture, implementation, and best practices."
slug: "distributed-locks---architecture"
category: "system-design"
tags:
  - "system-design"
  - "distributed-locks"
  - "architecture"
difficulty: "Intermediate"
readingTime: "5 min read"
published: "2026-12-24"
updated: "2026-12-24"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-24T13:40:09Z"
version: "1.0"
---

## TL;DR
Distributed locks provide mutual exclusion across independent, stateless compute nodes to prevent race conditions in shared resource access. By implementing a linearizable state store—typically using consensus algorithms like Raft or Paxos—they ensure consistency in distributed environments where local synchronization primitives (mutexes/semaphores) fail to provide global visibility.

## Problem
In a single-process application, `sync.Mutex` or `pthread_mutex` effectively gates access to shared resources. However, as horizontal scaling progresses, distributed systems face the "split-brain" or "double-spend" problem. When multiple service instances attempt to modify the same shared state (e.g., database records, file system assets, or task queues), the lack of a global lock leads to:

1. **Lost Updates**: Concurrent read-modify-write cycles where the second write overwrites the first.
2. **Resource Exhaustion/Corruption**: Multiple instances initiating expensive jobs or writing to the same file descriptor simultaneously.
3. **Ghost Inconsistencies**: Nodes operating on stale cached data without a coordination mechanism to force a global synchronization point.

Without a distributed lock manager (DLM), engineers often rely on database `SELECT FOR UPDATE` patterns, which tie up DB connections, create contention bottlenecks, and fail to handle non-database resource coordination.

## Core Concept
A distributed lock must satisfy three fundamental properties:
*   **Safety (Mutual Exclusion)**: At any time, only one client can hold the lock.
*   **Liveness (Deadlock-free)**: Even if a client crashes while holding the lock, the lock must eventually be released (achieved via TTL/leases).
*   **Fault Tolerance**: The locking service remains functional as long as a majority of its nodes are alive (quorum).

The primary trade-off is between **Consistency** and **Availability** (CAP Theorem). Most production-grade DLMs choose Consistency (CP), prioritizing accuracy over lock availability during a partition event.

## How It Works
The lifecycle of a distributed lock involves a request-lease-heartbeat pattern:

1.  **Acquisition (Fence/Lease)**: The client requests a lock with a unique identifier (UUID) and a TTL.
2.  **State Transition**: The DLM stores the lock key with the client's UUID and an expiration timestamp. If the key exists, the request is rejected or queued.
3.  **Heartbeat (Renewal)**: The client periodically sends a "renew" request to extend the TTL. If the process dies, the TTL expires, and the lock is automatically released.
4.  **Fencing**: To prevent delayed processes from performing delayed writes, a monotonically increasing "fencing token" (version number) is attached to every protected I/O operation.

```text
[Client A]         [Lock Service (Consensus Group)]         [Client B]
    |                         |                                 |
    |----Acquire(Key, TTL)--->|                                 |
    |                         |---(Check Quorum)----->[State: Locked]
    |<---Success (Token 101)--|                                 |
    |                         |                                 |
    |---(Work)--------------->|                                 |
    |                         |                                 |
    |                         |<--------Acquire(Key, TTL)-------|
    |                         |---(Reject: Lock held by A)----->|
    |---(Heartbeat)---------->|                                 |
```

## Architecture
Distributed locks typically act as a sidecar or a client-side library interacting with a highly available state machine.

*   **Upstream**: Client services issue lock requests before invoking downstream dependencies.
*   **The Store**: Usually implemented using Etcd, Consul, or Redis (Redlock, though caution is advised). Etcd/Consul are preferred for their strict consistency guarantees via the Raft protocol.
*   **Isolation**: Locks should be granular. Avoid "coarse-grained" locking; lock only the specific resource entity ID, not the entire table or service category, to reduce contention.

## Example
Implementing a lock using `etcd` (a standard for Kubernetes-based architectures) in Go, utilizing a Lease to ensure liveness.

```go
package lock

import (
	"context"
	"go.etcd.io/etcd/client/v3"
	"go.etcd.io/etcd/client/v3/concurrency"
	"time"
)

// AcquireLock attempts to obtain a distributed lock with a specific TTL.
func AcquireLock(cli *clientv3.Client, lockKey string, ttl int) (*concurrency.Session, *concurrency.Mutex, error) {
	// Create a session with a TTL to handle client crashes (Liveness)
	session, err := concurrency.NewSession(cli, concurrency.WithTTL(ttl))
	if err != nil {
		return nil, nil, err
	}

	mutex := concurrency.NewMutex(session, "/locks/"+lockKey)

	// Acquire blocks until lock is granted
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := mutex.Lock(ctx); err != nil {
		session.Close()
		return nil, nil, err
	}

	return session, mutex, nil
}
```

## Common Pitfalls
1.  **Fencing Token Neglect**: If a process pauses (e.g., GC pause) after acquiring a lock but before writing, the lock may expire. Another node acquires it, then the first node wakes up and performs a write. **Mitigation**: Always include a fencing token in your storage write-conditions (e.g., `UPDATE data SET val = X WHERE version < current_fencing_token`).
2.  **Clock Drift Reliance**: Never use wall-clock time (`time.Now()`) to determine lock expiration. Always use TTLs maintained by the distributed store.
3.  **Network Partitions**: A partition can cause a client to believe it still holds a lock while the quorum has expired it. **Mitigation**: Clients must verify the health of their lock session before finalizing any mutation.
4.  **Redlock Misuse**: Relying on the Redis "Redlock" algorithm in environments requiring strict ACID compliance. Redis is eventually consistent under certain failure modes; for critical financial/system state, use a CP system like Etcd or Zookeeper.

## Interview Questions
**Q: How do you handle a scenario where a process crashes while holding a distributed lock?**
*Answer*: You must implement leases (TTL-based). The lock service stores the lock with an expiration. If the holder crashes, it stops heartbeating; the lock service automatically expires the key after the TTL, allowing other nodes to acquire it, thus preventing permanent deadlock.

**Q: Why is fencing necessary if I already have a lock?**
*Answer*: Locks only provide mutual exclusion for the *acquisition* phase. They do not prevent a "zombie" process from performing an I/O operation if that process experienced a long GC pause or network delay after the lock was released. Fencing tokens provide a strictly increasing sequence number that downstream storage uses to reject stale writes from late-arriving requests.

## Further Reading
1.  **The Chubby Lock Service for Loosely-Coupled Distributed Systems** (Burrows, Google) - The foundational paper for lock-service architecture.
2.  **Etcd Documentation: Distributed Locks** - Best practices for implementing locking using the Raft consensus algorithm.
3.  **Designing Data-Intensive Applications** (Martin Kleppmann) - Specifically the chapter on "Coordination and Consensus."
