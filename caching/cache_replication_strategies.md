# Cache Replication Strategies

## Overview
Replication keeps copies of cached data on multiple nodes. It can improve read scalability and availability, but introduces replication lag, consistency decisions, and additional operational work.

## Common Approaches

### Primary-Replica
A primary accepts writes and sends updates to replicas. Reads may be served by replicas.

- Simple write ownership.
- Replica reads can be stale.
- Primary failure requires promotion or recovery.

### Active-Active
Multiple nodes accept writes. The system must resolve concurrent updates, often through conflict-resolution rules or data ownership.

### Partitioned Replication
Data is divided into partitions, and each partition may have one or more replicas. This combines sharding with redundancy.

## Important Design Questions
- Are writes synchronous or asynchronous?
- Can reads use replicas?
- What is the acceptable replication lag?
- How are conflicts resolved?
- How is a failed replica replaced?
- How are replicas resynchronized after downtime?

## Failure Considerations
Replication does not eliminate data loss or inconsistency. Asynchronous updates can be lost if a primary fails before replication completes. Monitor replication lag, node health, and failover events.

## Best Practices
Use replication for availability and read scaling, not as a substitute for a durable source of truth. Define recovery procedures and test failover regularly. Keep cache data reconstructable whenever possible.
