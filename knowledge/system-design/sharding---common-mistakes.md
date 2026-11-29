---
title: "Sharding - Common Mistakes"
description: "Comprehensive engineering guide to Sharding - Common Mistakes covering architecture, implementation, and best practices."
slug: "sharding---common-mistakes"
category: "system-design"
tags:
  - "system-design"
  - "sharding"
  - "common-mistakes"
difficulty: "Intermediate"
readingTime: "4 min read"
published: "2026-11-29"
updated: "2026-11-29"
source: "manual"
sourceUrl: ""
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-11-29T15:25:59Z"
version: "1.0"
---

## TL;DR
Sharding is a horizontal scaling strategy that distributes data across multiple nodes to bypass single-instance throughput and storage limits. Common mistakes in its implementation—such as suboptimal shard key selection, lack of rebalancing strategy, and failure to account for cross-shard query performance—often lead to "hot spots," operational outages, and systemic latency degradation.

## Problem
Systems without proper sharding architectures inevitably hit the "vertical scaling wall," where storage capacity, CPU, or I/O limits of a single primary database instance throttle application growth. However, transitioning to a sharded architecture introduces significant complexity. Common failures include:
* **The "Hot Shard" Syndrome:** Choosing a shard key with low cardinality or temporal correlation (e.g., `created_at`) causes a disproportionate volume of write operations to hit a single node.
* **Query Amplification:** Naive implementations that scatter-gather across all shards for common queries result in tail-latency spikes that scale linearly with the number of shards.
* **Operational Blind Spots:** Insufficient tooling for live resharding or migration leads to extended maintenance windows and data inconsistency during cluster expansion.

## Core Concept
Sharding (horizontal partitioning) partitions a dataset into disjoint subsets, each hosted on a distinct node. The fundamental invariant is the mapping function: `ShardID = f(Key)`. 
* **Key-based Sharding:** Using a hash of the key (e.g., `hash(user_id) % N`) provides uniform distribution but makes range scans inefficient.
* **Range-based Sharding:** Partitioning by key ranges (e.g., `A-G`, `H-M`) supports range queries but risks hot spots if traffic is non-uniform.
* **Directory-based Sharding:** A lookup table (Shard Map) tracks the location of data. While flexible, it introduces a single point of failure and a network round-trip overhead for every access.

## How It Works
1. **Request Ingress:** An application or middleware layer receives a query containing the shard key.
2. **Routing:** The routing logic uses a shard map or consistent hashing algorithm to determine the target node.
3. **Execution:** The request is dispatched to the specific physical node.
4. **Aggregation (if needed):** If the query is cross-shard, the coordinator merges partial results.

```text
[Client] -> [App Layer / Router]
                |
        +-------+-------+
        |               |
 [Shard Map/Hash]  [Coordination]
        |               |
 [Node A] [Node B] [Node C]
 (1-100) (101-200) (201-300)
```

## Architecture
In a production environment, the sharding layer acts as a service-level middleware or is integrated directly into the database driver. 
* **Gateway Layer:** Stateless proxies (e.g., Vitess for MySQL, Citus for Postgres) intercept SQL and handle shard routing, connection pooling, and cross-shard merging.
* **Failure Domains:** Each shard should ideally be an independent High Availability (HA) cluster (Leader-Follower). If one shard fails, only a subset of users/data becomes unavailable, limiting the blast radius.
* **Global vs. Local:** Master data (e.g., configuration tables) is often replicated across all shards to avoid cross-shard JOINs, while transactional data is strictly partitioned.

## Example
Implementing a consistent hashing router to prevent "hot spots" when adding or removing shards.

```go
package sharding

import (
	"crypto/sha256"
	"encoding/binary"
	"errors"
	"sort"
)

type HashRing struct {
	nodes []uint64
	mapTo map[uint64]string // Hash value to Node address
}

// GetNode resolves a key to a specific shard node.
func (h *HashRing) GetNode(key string) (string, error) {
	if len(h.nodes) == 0 {
		return "", errors.New("no shards available")
	}

	hash := hashKey(key)
	// Find the first node with hash >= key hash (Consistent Hashing)
	idx := sort.Search(len(h.nodes), func(i int) bool {
		return h.nodes[i] >= hash
	})

	// Wrap around the ring
	if idx == len(h.nodes) {
		idx = 0
	}

	return h.mapTo[h.nodes[idx]], nil
}

func hashKey(key string) uint64 {
	h := sha256.Sum256([]byte(key))
	return binary.BigEndian.Uint64(h[:8])
}
```

## Common Pitfalls
1. **Choosing a Non-Scalable Shard Key:** Using a key that cannot be easily re-partitioned (e.g., `region_id` where one region contains 90% of traffic). 
   * *Mitigation:* Compound shard keys or a secondary "tenant_id" prefix to allow for "shard-splitting."
2. **Ignoring Cross-Shard Joins:** Attempting to join data across different nodes results in high latency and complex distributed transaction management (Two-Phase Commit).
   * *Mitigation:* Denormalize data or perform application-level joins.
3. **Lack of Automated Rebalancing:** Designing a static shard count (e.g., 16 shards) that requires manual data migration when capacity is reached.
   * *Mitigation:* Use consistent hashing or a virtual node (vnode) abstraction to abstract physical nodes from logical shards.
4. **"Scatter-Gather" Queries:** Allowing unbounded queries that hit every shard in the cluster.
   * *Mitigation:* Enforce mandatory shard key filters in the query interface.

## Interview Questions
1. **Question:** How would you handle a scenario where one shard exceeds its storage capacity compared to others?
   * **Answer:** Explain the "split" operation. Migrate a subset of the hash range or specific keys to a new physical node. Emphasize the need for zero-downtime migration, utilizing replication logs (binlog/WAL) to sync the delta during the transition.
2. **Question:** Why is "Consistent Hashing" preferred over simple modulo-based sharding (`shard = key % N`)?
   * **Answer:** Modulo sharding causes massive cache misses and data movement when `N` changes. Consistent hashing maps keys to a virtual ring, ensuring that only `K/N` keys need to be remapped during a cluster resize, minimizing I/O overhead.

## Further Reading
* *Designing Data-Intensive Applications* (Martin Kleppmann), Chapter 6: Partitioning.
* *Vitess Documentation:* "Sharding Concepts" (vitess.io).
* *Dynamo: Amazon’s Highly Available Key-value Store* (DeCandia et al., SOSP 2007).
