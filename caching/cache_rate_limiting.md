# Cache-Based Rate Limiting

## Overview
A cache can store counters and timestamps used to enforce request limits. Because counters are shared across application instances, an atomic cache operation is important.

## Common Algorithms

### Fixed Window
Count requests during a fixed interval.

- Easy to implement.
- Can allow bursts around window boundaries.

### Sliding Window Log
Store request timestamps and count those within the active interval.

- Accurate for rolling limits.
- Uses more memory and requires cleanup.

### Sliding Window Counter
Combines adjacent fixed windows to approximate a rolling count with less storage.

### Token Bucket
Tokens are added at a configured rate. Each request consumes a token.

- Supports controlled bursts.
- Requires atomic token updates.

## Key Design
A rate-limit key may include the identity, route, and time period:

`rate:{tenant_id}:{user_id}:{route}`

Avoid placing sensitive personal information directly in keys. Use stable identifiers or a safe hash where appropriate.

## Distributed Correctness
Use atomic increments, transactions, or server-side scripts so concurrent requests cannot bypass the limit.

Define behavior when the cache is unavailable: fail open, fail closed, or use a local emergency limit.

## Operations
Monitor allowed and rejected requests, counter errors, and hot keys. Set expiration on counters to prevent unbounded growth.

## Security
Apply limits at multiple levels when needed, such as IP, account, tenant, and expensive endpoint. Rate limiting complements authentication and abuse detection; it does not replace them.
