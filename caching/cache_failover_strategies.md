# Cache Failover Strategies

## Overview
A cache outage should not automatically make the entire application unavailable. A failover strategy defines how requests behave when the cache is slow, unreachable, or returning errors.

## Common Strategies

### Fail Open
The application bypasses the cache and reads from the authoritative data source.

- Advantage: requests may continue during a cache outage.
- Risk: the database may receive a sudden traffic surge.

### Fail Closed
The application rejects or delays requests when the cache is unavailable.

- Advantage: protects systems where cached data is required for safe operation.
- Risk: reduces availability.

### Local Fallback
An application instance uses a small local cache when the shared cache is unavailable.

- Advantage: can preserve some read capacity.
- Risk: local entries may be stale or inconsistent across instances.

## Protective Controls
- Set connection and command timeouts.
- Use bounded retries with backoff and jitter.
- Apply circuit breakers to stop repeated calls to an unhealthy cache.
- Limit fallback concurrency to protect the database.
- Define stale-data behavior explicitly.
- Alert on cache errors, latency, and fallback traffic.

## Recovery
When the cache returns, avoid flooding it with simultaneous repopulation requests. Restore traffic gradually, monitor memory and latency, and allow hot entries to rebuild safely.

## Testing
Simulate network partitions, node restarts, timeouts, authentication failures, and partial cluster outages. Verify that fallback behavior matches the application's availability and correctness requirements.
