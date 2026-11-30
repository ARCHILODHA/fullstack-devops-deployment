# Cache Consistency Models

## Overview
A consistency model defines how closely cached data reflects the authoritative data source. The appropriate model depends on whether stale reads are acceptable and how quickly updates must become visible.

## Common Models

### Strong Consistency
A read observes the latest committed write. Achieving this across distributed caches can require coordination and may increase latency or reduce availability during failures.

### Eventual Consistency
Updates propagate asynchronously. Replicas may temporarily return older values but converge when updates are delivered successfully.

### Read-Your-Writes
A client that updates a value should see its own update on subsequent reads. This can be implemented by routing that client's reads to the primary source or by updating or invalidating its cache entry.

### Bounded Staleness
Cached values may be old, but only within a defined time or version window. TTLs can help bound time-based staleness, although expiration alone does not guarantee immediate freshness.

## Techniques
- Write-through updates the cache as part of the write path.
- Cache invalidation removes entries after source changes.
- Version numbers help detect older values.
- Pub/Sub or event streams distribute update notifications.
- Short TTLs reduce the stale-data window but may increase origin traffic.

## Choosing a Model
Use stronger guarantees for balances, inventory reservations, permissions, and other correctness-sensitive data.

Eventual consistency may be appropriate for product descriptions, public profiles, and analytics summaries.

## Operational Guidance
Document the maximum acceptable staleness for each data type. Test delayed events, lost invalidations, replica lag, and cache outages. Do not assume that a short TTL alone provides strong consistency.
