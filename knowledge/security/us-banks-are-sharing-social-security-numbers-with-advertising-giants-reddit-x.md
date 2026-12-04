---
title: "US banks are sharing Social Security numbers with advertising giants Reddit, X"
description: "Top Hacker News engineering discussion: US banks are sharing Social Security numbers with advertising giants Reddit, X."
slug: "us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-x"
category: "security"
tags:
  - "hackernews"
  - "security"
difficulty: "Intermediate"
readingTime: "5 min read"
published: "2026-12-04"
updated: "2026-12-04"
source: "hackernews"
sourceUrl: "https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/"
provider: "gemini"
model: "gemini-2.5-flash"
generatedAt: "2026-12-04T14:40:32Z"
version: "1.0"
---

## TL;DR
The integration between financial institutions and ad-tech platforms like Reddit and X often utilizes PII-based "hashed identifiers" (SHA-256) for cross-platform attribution and audience matching. This practice creates massive data-privacy liabilities, as the pipeline often fails to enforce strict data-minimization invariants, resulting in the unauthorized transmission of high-entropy identifiers that can facilitate re-identification attacks.

## Problem
Modern digital banking architecture necessitates high-fidelity attribution to optimize customer acquisition costs (CAC). Banks rely on pixel-based tracking and Server-Side Tagging (SST) to bridge the gap between user activity on public web platforms and secure banking environments.

The engineering bottleneck arises from the "Identity Resolution" requirement. Systems struggle to map a pseudonymous user on a social platform to an actual customer record without sharing PII. Engineers often resolve this by sending hashed PII (like SSNs or emails) to third-party ad-tech APIs, assuming that hashing equals anonymization. This is a flawed assumption; if the salt is compromised or the data set is large enough, collision attacks or precomputed rainbow tables can effectively deanonymize the user. The primary architectural failure is the lack of a "Data Clean Room" (DCR) boundary, causing PII to leak into high-exposure, low-trust advertising pipelines.

## Core Concept
The core mechanism is **Deterministic Identity Linking**. It relies on the assumption that a persistent, immutable identifier (SSN) or a high-entropy string (Email/Phone) acts as a universal join-key across disjoint database schemas.

*   **Hashing Invariant:** The pipeline typically applies SHA-256 or similar algorithms to strings before transmission. However, without a cryptographically secure, per-partner salt (HMAC), the output is deterministic and vulnerable.
*   **Ad-Tech Attribution API:** These APIs treat hashed identifiers as "First-Party Data." The trade-off is high conversion tracking accuracy versus the risk of massive data exfiltration from the bank's secure perimeter into the ad-tech vendor's multi-tenant ecosystem.
*   **Privacy-Preserving Computation:** The goal is to move from sending raw or hashed PII to using techniques like Private Set Intersection (PSI), which allows two parties to calculate the intersection of their datasets without revealing individual identifiers.

## How It Works
The lifecycle of this data flow generally follows a "server-to-server" webhook or batch export pattern.

1.  **Ingress:** A user performs an action (e.g., signup, loan inquiry) on a bank domain.
2.  **Transformation:** The application layer intercepts the event, extracts the PII, and applies a hashing algorithm.
3.  **Transmission:** The data is pushed to a third-party SDK or a direct API endpoint controlled by platforms like X or Reddit.
4.  **Resolution:** The ad-tech giant attempts to match the hash against their own user graph to correlate the bank's user with an existing account.

**Data-Flow Diagram:**
```text
[Bank DB] -> [Middleware/Privacy Proxy] -> [PII Hashing Module]
                                                 |
                                         (Encrypted TLS 1.3)
                                                 v
[Public Cloud/CDN] <------- [Ad-Tech API Gateway] <------- [Ad-Tech Data Warehouse]
```

## Architecture
In a production-hardened environment, this interaction should be isolated behind a **Privacy Gateway**. 
*   **Failure Domains:** If the hashing logic resides within the core monolithic banking application, a logic error could leak unhashed data into the vendor-bound queue.
*   **Boundary Isolation:** The pipeline must include a Data Loss Prevention (DLP) scanner that validates schema compliance and prevents unauthorized fields (like full SSNs) from being processed by external export services.
*   **Scaling:** As traffic scales, these event pipelines must be asynchronous (e.g., Kafka/PubSub) to ensure that downstream network latency from ad-tech APIs does not backpressure the core transactional banking system.

## Example
Below is a Rust-based implementation demonstrating a hardened way to handle PII attribution using HMAC-SHA256 with a strictly guarded key, contrasting the unsafe raw-hashing pattern.

```rust
use hmac::{Hmac, Mac};
use sha2::Sha256;

type HmacSha256 = Hmac<Sha256>;

struct AdAttributionPayload {
    hashed_pii: String,
}

/// Hardened attribution service.
/// Uses a secret salt to prevent rainbow table attacks.
pub fn prepare_attribution_data(pii_value: &str, secret_salt: &[u8]) -> Result<AdAttributionPayload, String> {
    // Basic guard: ensure no raw SSN ever leaves the boundary
    if pii_value.len() < 9 {
        return Err("Invalid identifier format".to_string());
    }

    let mut mac = HmacSha256::new_from_slice(secret_salt)
        .map_err(|_| "Failed to initialize HMAC")?;
    
    mac.update(pii_value.as_bytes());
    
    let result = mac.finalize();
    Ok(AdAttributionPayload {
        hashed_pii: hex::encode(result.into_bytes()),
    })
}
```

## Common Pitfalls
1.  **Static Salting:** Using a hardcoded, global salt across all vendors. If the secret is leaked, the entire history of "anonymized" data can be brute-forced. **Mitigation:** Use per-partner, rotated secrets stored in a Hardware Security Module (HSM).
2.  **Over-collection:** Sending more identifiers than necessary (e.g., sending both SSN and Phone Number). **Mitigation:** Enforce "Need-to-Know" schema validation where the middleware strips non-essential metadata.
3.  **Data Persistence in Logs:** Middleware often logs request bodies for debugging, inadvertently writing PII/Hashes to log aggregation platforms (Splunk/ELK) with broader access than the production DB. **Mitigation:** Implement regex-based masking at the logger interceptor level.

## Interview Questions
1.  **Staff Level:** "How would you design a system that allows ad-tech platforms to verify the existence of a user without revealing the user's SSN or email, even to the ad-tech platform itself?"
    *   *Model Answer:* Discuss **Private Set Intersection (PSI)**. The bank and the ad-tech vendor perform a multi-party computation where they exchange encrypted values and only receive the intersection set without decrypting the underlying identifiers.
2.  **Intermediate Level:** "If you are tasked with auditing a vendor integration for PII leaks, what artifacts would you analyze?"
    *   *Model Answer:* Inspect egress traffic (Egress filtering/Proxy logs), check the code's hashing logic for the presence of salts, and verify the data retention policy in the vendor's contract (to ensure hashes are not persisted indefinitely).

## Further Reading
*   *RFC 2104: HMAC: Keyed-Hashing for Message Authentication.*
*   *NIST SP 800-122: Guide to Protecting the Confidentiality of Personally Identifiable Information (PII).*
*   *Introduction to Private Set Intersection (PSI) protocols in Privacy-Preserving Computation literature.*
