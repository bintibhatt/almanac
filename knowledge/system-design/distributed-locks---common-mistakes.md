---
title: "Distributed Locks - Common Mistakes"
description: "Comprehensive engineering guide to Distributed Locks - Common Mistakes covering architecture, implementation, and best practices."
slug: "distributed-locks---common-mistakes"
category: "system-design"
tags:
  - "system-design"
  - "distributed-locks"
  - "common-mistakes"
difficulty: "Intermediate"
readingTime: "12 min read"
published: "2026-12-28"
updated: "2026-12-28"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-28T16:15:03Z"
version: "1.0"
---

## TL;DR

Distributed locks enforce mutual exclusion across decoupled compute nodes, but they frequently fail due to unsafe assumptions about time, network reliability, and process execution bounds. Common mistakes—such as ignoring stop-the-world process pauses, treating locks as absolute security guarantees without downstream fencing tokens, and relying on loose clock synchronization—lead to severe data corruption and race conditions. Implementing production-safe distributed locking requires treating locks as advisory leases and enforcing monotonically increasing fencing tokens at the storage boundary.

---

## Problem

Building distributed systems often requires guaranteeing that exactly one process mutates a shared resource at any given moment. In a single-node context, operating system mutexes or language-level primitives (e.g., `sync.Mutex` in Go, `pthread_mutex` in C) rely on shared memory and kernel scheduling to enforce mutual exclusion safely. In a distributed topology, processes run on distinct physical hardware connected over an asynchronous network, invalidating all shared-memory assumptions.

Systems designed around naive distributed locks routinely suffer from critical failure modes:

```
Process A                  Lock Manager                  Process B               Storage Engine
   |                            |                            |                         |
   |--- Acquire Lock ---------->|                            |                         |
   |<-- Granted (TTL: 5s) ------|                            |                         |
   |                            |                            |                         |
   | [STW GC / Pause: 7s]       |                            |                         |
   | ... (Lock Expires) ........|                            |                         |
   |                            |<-- Acquire Lock -----------|                         |
   |                            |--- Granted (TTL: 5s) ----->|                         |
   |                            |                            |--- Write (Token: None)->| [ACCEPTED]
   | (Resumes execution)        |                            |                         |
   |--- Write (Token: None)----------------------------------------------------------->| [CORRUPTION!]
```

1. **Unbounded Process Pauses:** A process acquiring a lock with a time-to-live (TTL) can experience an unexpected pause due to Stop-The-World (STW) Garbage Collection, OS thread context switching, page faults, or hypervisor CPU throttling. If the pause exceeds the TTL, the lock expires while the process still believes it holds exclusive access.
2. **Non-Linearizable Datastores:** Deploying locking logic on datastores with asynchronous replication (e.g., standard master-replica Redis configurations) risks lock duplication during failover events. If a master grants a lock and crashes before replicating the key to a replica, the promoted replica will re-grant the lock to a second process.
3. **Un-Atomic Release Operations:** Using naive key deletion (`DEL lock_key`) to release locks causes race conditions. If Process A's execution spills past the TTL and Process B acquires the lock, Process A's final release step will delete Process B's active lock, exposing downstream systems to unbounded concurrent execution.
4. **Lack of Downstream Storage Validation:** Engineers frequently treat the lock acquisition response as a total execution shield, failing to pass authorization tokens down to the underlying storage engines (PostgreSQL, S3, DynamoDB) to reject out-of-order writes.

---

## Core Concept

To eliminate distributed lock vulnerabilities, engineers must evaluate distributed systems through the lens of **Asynchronous System Models with Unreliable Clocks**.

```
+---------------------------------------------------------------------------------+
|                              DISTRIBUTED LOCK PRIMITIVES                        |
+----------------------------------------------------+----------------------------+
| ADVISORY LEASE (Control Plane)                     | FENCING TOKEN (Data Plane) |
+----------------------------------------------------+----------------------------+
| - Time-bounded acquisition (TTL)                   | - Monotonically increasing |
| - Managed via Consensus (Etcd) or Memory (Redis)   |   integer (e.g., z = 8472) |
| - Coordinates execution intent                     | - Enforced at Storage layer|
| - Can fail due to STW GC/Network Jitter            | - Rejects any z < z_max    |
+----------------------------------------------------+----------------------------+
```

### Safety vs. Liveness

- **Safety ("Nothing bad happens"):** At most one process can successfully mutate the underlying resource at any point in physical time.
- **Liveness ("Something good eventually happens"):** The system must not deadlock; if a node crashes while holding a lock, other nodes must eventually acquire it.

Time-to-Live (TTL) mechanisms guarantee **Liveness** by forcing locks to auto-expire. However, TTLs fundamentally undermine **Safety** if used as the sole mechanism of mutual exclusion.

### Fencing Tokens

The definitive computer science solution for distributed lock safety (formulated by Martin Kleppmann) is the **Fencing Token**. A fencing token is a monotonically increasing counter returned by the lock service every time a lock is acquired. 

When the worker process attempts to perform a write operation against the target storage system, it must attach this fencing token to the request payload. The target storage system maintains its own state of the maximum fencing token it has processed and explicitly rejects any write request containing a token less than or equal to its recorded maximum.

### Consensus-Based vs. Memory-Based Locks

- **Consensus-Based Systems (Etcd, Consul, ZooKeeper):** Rely on algorithms like Raft or Multi-Paxos. They require a linearizable quorum consensus to grant or renew leases. They provide strong safety guarantees at the cost of higher acquisition latency and network overhead.
- **In-Memory Caches (Redis single-instance / Redlock):** Offer high-throughput lock acquisition. Single-instance Redis relies on atomic Lua scripts; Redlock attempts distributed consensus across multiple independent Redis instances. However, Redlock relies heavily on bounded clock drift assumptions, making it unsuitable for safety-critical operations without downstream fencing tokens.

---

## How It Works

Distributed locking mechanisms execute in four lifecycle phases: **Acquisition**, **Renewal (Watchdog)**, **Resource Mutation with Fencing**, and **Atomic Release**.

```
    [ Worker Process ]        [ Lock Manager (Etcd/Redis) ]        [ Storage System ]
            |                               |                              |
            |--- 1. Acquire Lock (CAS) ---->|                              |
            |<-- 2. Granted (Token = 104) --|                              |
            |                               |                              |
            |--+ 3. Heartbeat Renewal Loop  |                              |
            |  |    (Periodic Lease Extend) |                              |
            |--+                            |                              |
            |                               |                              |
            |--- 4. Mutate State (Req + Token: 104) ---------------------->|
            |                               |                              | Check: 104 > 103
            |                               |                              | Status: ACCEPTED
            |                               |                              | Storage Max = 104
            |<-- 5. Ack Success -------------------------------------------|
            |                               |                              |
            |--- 6. Release (Atomic Script)->|                              |
            |<-- 7. Lock Released ----------|                              |
```

### Phase 1: Acquisition Protocol
The client executes an atomic Compare-And-Swap (CAS) command against the state store. The payload contains a unique acquisition identifier (UUIDv4) and a TTL.
* **Redis Syntax:** `SET lock:resource_id client_uuid NX PX 5000`
* **Etcd Mechanics:** Create a transaction (`Txn`) that checks if the key's revision is `0`, setting a key bound to a Lease ID if true.

The lock manager returns both an acknowledgment and an incremented epoch counter (the Fencing Token).

### Phase 2: Autonomous Watchdog (Lock Renewal)
Because processes cannot predict exact task execution times, hardcoding long TTLs damages liveness (unresponsive systems during crashes), while short TTLs damage safety. 

A production client spawns a background thread or goroutine—the **Watchdog**. While the primary work context remains active, the watchdog fires periodic renewal heartbeats at intervals defined by $T_{heartbeat} = \frac{TTL}{3}$. The renewal script resets the key's expiration *only* if the current value matches the client's unique UUID.

### Phase 3: Storage Layer Validation
The client sends its mutation payload alongside the monotonically increasing token:
$$\text{State Update} \implies \text{Value: } v, \text{FencingToken: } z$$

The storage layer executes the write inside an atomic transaction:
```sql
UPDATE target_table 
SET data = 'new_value', last_fencing_token = 104 
WHERE resource_id = 'res_abc' AND last_fencing_token < 104;
```
If a stale worker (woken up from a GC pause) attempts a write with $z = 103$, the `WHERE` clause evaluates to false, matching 0 rows, and the stale write is safely isolated and discarded.

### Phase 4: Atomic Conditional Release
The lock client must release the lock using an atomic script to avoid deleting a lock that expired and was re-acquired by another node.

---

## Architecture

Distributed locks exist as a control-plane primitive overlaid on top of worker networks and storage infrastructures.

```
+-----------------------------------------------------------------------------------+
|                                  CLIENT LAYER                                     |
|  +---------------------------+                 +-------------------------------+  |
|  | Worker Node 1             |                 | Worker Node 2                 |  |
|  |  +---------------------+  |                 |  +-------------------------+  |  |
|  |  | Business Task       |  |                 |  | Business Task           |  |  |
|  |  +---------------------+  |                 |  +-------------------------+  |  |
|  |  | Watchdog Goroutine  |  |                 |  | Watchdog Goroutine      |  |  |
|  |  +---------------------+  |                 |  +-------------------------+  |  |
|  +--------------+------------+                 +---------------+---------------+  |
+-----------------|----------------------------------------------|------------------+
                  |                                              |
                  v                                              v
+----------------------------------+           +------------------------------------+
| CONTROL PLANE: LOCK PROVIDER     |           | DATA PLANE: RESOURCE STORAGE       |
| (Etcd Cluster / Redis Primary)   |           | (RDBMS / Object Store / DynamoDB)   |
|                                  |           |                                    |
| - Key: /locks/resource_123       |           | - Resource: item_123               |
| - Value: uuid-worker-1           |           | - Current Value: "data"            |
| - Monotonic Counter: 104         |           | - Max Fencing Token: 104           |
+----------------------------------+           +------------------------------------+
```

### Boundary Isolation & Network Topology
- **Control Plane Isolation:** Lock store network interfaces should be segregated from high-throughput application traffic. Latency spikes on the lock service immediately impair the watchdog's ability to maintain leases, causing cascading task cancellations.
- **Fail-Safe Defaults:** If a worker loses connectivity to the Lock Provider, its internal control circuit breaker must cancel the execution `context.Context` governing the local business task immediately, aborting local processing before the storage layer is invoked.

---

## Example

The following Go implementation demonstrates a production-grade Redis-backed distributed lock with monotonic fencing token support, dynamic watchdog lifecycle management, context-aware execution bounds, and atomic Lua release execution.

```go
package distlock

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"fmt"
	"sync"
	"sync/atomic"
	"time"

	"github.com/redis/go-redis/v9"
)

var (
	ErrLockAcquisitionFailed = errors.New("distlock: failed to acquire lock; key already held")
	ErrLockReleased          = errors.New("distlock: lock lost or already released")
	ErrStaleFencingToken     = errors.New("distlock: fencing token rejected by downstream store")
)

// Monotonic counter to generate safe incremental fencing tokens locally or via sequence stores.
var globalFencingCounter uint64

const (
	// Lua script to atomically extend key TTL only if value matches client ID.
	renewLuaScript = `
		if redis.call("get", KEYS[1]) == ARGV[1] then
			return redis.call("pexpire", KEYS[1], ARGV[2])
		else
			return 0
		end
	`
	// Lua script to atomically release key only if value matches client ID.
	releaseLuaScript = `
		if redis.call("get", KEYS[1]) == ARGV[1] then
			return redis.call("del", KEYS[1])
		else
			return 0
		end
	`
)

type Lock struct {
	client       *redis.Client
	key          string
	value        string
	ttl          time.Duration
	fencingToken int64

	cancelWatchdog context.CancelFunc
	wg             sync.WaitGroup
	isReleased     atomic.Bool
}

func NewLock(client *redis.Client, key string, ttl time.Duration) *Lock {
	randomBytes := make([]byte, 16)
	_, _ = rand.Read(randomBytes)
	return &Lock{
		client: client,
		key:    fmt.Sprintf("lock:%s", key),
		value:  hex.EncodeToString(randomBytes),
		ttl:    ttl,
	}
}

func (l *Lock) FencingToken() int64 {
	return l.fencingToken
}

// Acquire attempts to acquire the lock and starts the renewal watchdog.
func (l *Lock) Acquire(ctx context.Context) error {
	// Generate monotonic fencing token (In real setups, fetch from sequence generator/Etcd Revision)
	token := atomic.AddUint64(&globalFencingCounter, 1)

	// SET key value NX PX ttl
	acquired, err := l.client.SetNX(ctx, l.key, l.value, l.ttl).Result()
	if err != nil {
		return fmt.Errorf("redis setnx error: %w", err)
	}
	if !acquired {
		return ErrLockAcquisitionFailed
	}

	l.fencingToken = int64(token)
	l.isReleased.Store(false)

	// Spawn background watchdog thread for lease auto-renewal
	watchdogCtx, cancel := context.WithCancel(context.Background())
	l.cancelWatchdog = cancel
	l.wg.Add(1)

	go l.runWatchdog(watchdogCtx)

	return nil
}

// runWatchdog periodically extends the TTL of the lock while active.
func (l *Lock) runWatchdog(ctx context.Context) {
	defer l.wg.Done()
	ticker := time.NewTicker(l.ttl / 3)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			if l.isReleased.Load() {
				return
			}
			ttlMs := int64(l.ttl / time.Millisecond)
			res, err := l.client.Eval(ctx, renewLuaScript, []string{l.key}, l.value, ttlMs).Int64()
			if err != nil || res == 0 {
				// Lock was lost, expired, or redis failed; stop watchdog
				return
			}
		}
	}
}

// Release cleanly stops the watchdog and executes an atomic conditional delete.
func (l *Lock) Release(ctx context.Context) error {
	if !l.isReleased.CompareAndSwap(false, true) {
		return ErrLockReleased
	}

	// Stop watchdog goroutine and wait for exit
	if l.cancelWatchdog != nil {
		l.cancelWatchdog()
		l.wg.Wait()
	}

	// Execute atomic deletion using Lua
	res, err := l.client.Eval(ctx, releaseLuaScript, []string{l.key}, l.value).Int64()
	if err != nil {
		return fmt.Errorf("redis script execution failure: %w", err)
	}
	if res == 0 {
		return ErrLockReleased
	}

	return nil
}

// TargetStorageEngine simulates a relational database enforcing fencing tokens.
type TargetStorageEngine struct {
	mu               sync.Mutex
	lastFencingToken int64
	state            string
}

func (s *TargetStorageEngine) MutateState(ctx context.Context, payload string, token int64) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	// Strict Monotonic Check: Reject stale tokens resulting from STW GC or network delay
	if token <= s.lastFencingToken {
		return fmt.Errorf("%w: received token %d, but state is at token %d", 
			ErrStaleFencingToken, token, s.lastFencingToken)
	}

	s.state = payload
	s.lastFencingToken = token
	return nil
}
```

---

## Common Pitfalls

### 1. Treating Redlock as Safe Without Downstream Fencing
Engineers adopt the Redis Redlock algorithm believing it provides safety against single-node crashes. However, Redlock makes explicit timing assumptions (system clocks across all nodes must have a bounded drift rate). If a node experiences an OS-level clock jump (e.g., NTP step updates) or an asymmetric network split, Redlock will grant the lock twice. 

*Mitigation:* Use consensus engines (Etcd/ZooKeeper) for control-plane lock acquisition, and *always* enforce monotonic fencing tokens at the storage boundary regardless of the lock provider.

### 2. Failing to Tie Application Lifecycles to Lock Contexts
Acquiring a lock without linking its lifetime to an application context (`context.Context` in Go) allows the application to continue heavy compute or database execution *after* the watchdog fails to renew the lock.

*Mitigation:* Create a child context derived from the watchdog status. Cancel this context immediately if lock renewal fails, causing downstream database calls to fail fast.

### 3. Missing Retries with Exponential Backoff and Jitter
High lock contention across hundreds of worker nodes can create a "thundering herd" problem. If workers continuously poll Redis/Etcd at fixed intervals upon lock failure, they can saturate CPU and network resources.

*Mitigation:* Implement truncated exponential backoff with full jitter before re-attempting lock acquisition:
$$T_{wait} = \text{Random}(0, \min(T_{max}, T_{base} \times 2^{\text{attempt}}))$$

### 4. Ignoring Storage Engine Support for Conditional Writes
If the underlying database engine cannot perform atomic conditional updates (e.g., legacy third-party APIs, unstructured file systems), fencing tokens cannot be checked natively at write time.

*Mitigation:* Introduce an intermediate metadata gatekeeper (like an transactional store or relational staging table) that checks fencing tokens before committing updates to un-fenced downstream targets.

---

## Interview Questions

### Question 1 (Staff Level)
*A team presents a system where worker nodes acquire a lock in single-instance Redis using `SET key token NX PX 30000`. The task takes 10 seconds. Is this lock design safe against concurrent mutation? Why or why not?*

**Model Answer:**
No, the system is fundamentally unsafe. 
First, while the 30-second TTL exceeds the expected 10-second run time, it relies on an un-guaranteed execution bound. If the worker encounters a Stop-The-World (STW) garbage collection pause, OS thread starvation, or slow I/O exceeding 30 seconds, the key will expire in Redis. A second worker can acquire the lock, leading to dual execution.

Second, the system lacks an auto-renewing watchdog mechanism and, more critically, fails to pass a monotonic **fencing token** to the target storage system. Without downstream storage validation (`WHERE last_fencing_token < incoming_token`), the delayed worker will eventually wake up and write its stale state over the second worker's updates, corrupting data.

---

### Question 2 (Principal/Architect Level)
*How do Etcd leases and Redis locks differ when handling node network partitions, and how does each impact System Safety vs. Liveness?*

**Model Answer:**
Etcd relies on the **Raft consensus algorithm**, prioritizing **Safety** over Liveness. If an Etcd node is partitioned from the quorum majority, it cannot grant locks or extend leases. A client connected to the minority partition will fail to renew its lease, causing it to lose the lock. The lock can only be acquired by a node that can communicate with the Raft quorum.

Redis (in a standard Primary-Replica setup) relies on **asynchronous replication**, prioritizing **Liveness** and throughput. If a primary node accepts a lock acquisition and is partitioned or crashes before replicating the write to a replica, the promoted replica will not contain the key. A second client can acquire the same lock immediately, violating Safety. Redlock attempts to improve this using multiple independent nodes, but remains subject to clock skew vulnerabilities, whereas Etcd guarantees strong linearizability without relying on synchronized system clocks.

---

## Further Reading

1. **How to do Distributed Locking (Martin Kleppmann)**  
   *Analysis of distributed lock timing models and the necessity of fencing tokens.*  
   URL: https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html

2. **The Chubby Lock Service for Loosely-Coupled Distributed Systems (Mike Burrows, Google)**  
   *The foundational paper detailing Google's design for coarse-grained distributed synchronization.*  
   URL: https://research.google/pubs/pub27897/

3. **Designing Data-Intensive Applications (Chapter 8: The Trouble with Distributed Systems)**  
   *Author: Martin Kleppmann. O'Reilly Media.*  
   Detailed discussion of unreliable clocks, process pauses, and consensus primitives.

4. **Etcd Documentation: Concurrency & Lease API Mechanics**  
   *Official technical documentation on linearizable transactions and lease management.*  
   URL: https://etcd.io/docs/v3.5/learning/api/#lease-api
