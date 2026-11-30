# Cache Benchmarking

## Overview
Cache benchmarking measures whether a caching change improves application performance and reduces load on the origin system. A useful benchmark reflects real request patterns rather than only measuring idealized cache reads.

## Important Metrics
- **Hit rate:** proportion of requests served by the cache.
- **Miss rate:** proportion requiring a fallback lookup.
- **Read latency:** measure median and tail latency such as p95 and p99.
- **Throughput:** operations completed per second.
- **Origin load:** database or service requests avoided or generated.
- **Resource use:** memory, CPU, network bandwidth, and connection count.

## Benchmark Scenarios

1. Cold cache: start with no entries.
2. Warm cache: populate typical entries before measuring.
3. Mixed workload: combine reads, writes, and invalidations.
4. Skewed workload: simulate a small number of frequently accessed keys.
5. Expiration workload: allow many entries to expire during the test.
6. Failure workload: test cache timeouts and temporary unavailability.

## Method

1. Establish a baseline without the proposed change.
2. Use representative data sizes and key distributions.
3. Keep application and infrastructure settings consistent.
4. Run tests long enough to observe warm-up and steady-state behavior.
5. Repeat runs and compare distributions, not only averages.
6. Record configuration, dataset size, concurrency, and software versions.

## Common Mistakes
- Benchmarking only a single key.
- Ignoring cache warm-up.
- Using unrealistically small values.
- Reporting average latency while hiding p99 spikes.
- Comparing runs with different hardware or traffic mixes.

## Reporting
Publish the workload, environment, configuration, results, and limitations. A higher hit rate is not automatically an improvement if memory cost, write latency, or tail latency becomes worse.
