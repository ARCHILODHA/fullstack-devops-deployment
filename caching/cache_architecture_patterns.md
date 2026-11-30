# Cache Architecture Patterns

## Overview
Cache architecture describes where cached data lives, how requests reach it, and how cached values are refreshed. Choosing the right architecture depends on latency requirements, data size, traffic patterns, consistency needs, and operational complexity.

## Common Architectures

### Client-Side Cache
The application or client stores frequently used data locally.
- Examples: in-memory application caches and browser-managed data.
- Benefits: very low read latency and fewer network requests.
- Trade-offs: data can become stale and each client may hold a different copy.

### Sidecar or Embedded Cache
A cache runs alongside an application instance or is embedded in its process.
- Benefits: fast local access and simple deployment.
- Trade-offs: memory is duplicated across instances and invalidation is harder.

### Shared Cache
Multiple application instances use a common cache service.
- Benefits: shared values, improved hit rates, and centralized operations.
- Trade-offs: network latency, service availability, and capacity become important.

### Multi-Level Cache
Requests check multiple cache levels, such as local memory followed by Redis and then a database.

1. Check the nearest cache.
2. On a miss, check the next level.
3. Populate missed levels after retrieving the value.
4. Return the value to the caller.

## Design Considerations
- Define which data is safe to cache.
- Set expiration and invalidation rules.
- Decide how cache failures affect application requests.
- Avoid making a cache a single point of failure.
- Measure hit rate, latency, memory usage, and origin load.

## Example Flow
A product request checks an in-process cache first. If absent, it checks Redis. If Redis also misses, the application queries the database and populates both cache levels.

## When to Use
Use multi-level caching when local latency matters but shared cache reuse is also valuable. Prefer a simpler shared cache when operational simplicity is more important than shaving a small amount of read latency.
