# Cache Query Results

## Overview
Query caching stores the result of an expensive database or service query so repeated requests can reuse it. It is useful for reports, search results, dashboards, and repeated aggregations.

## Designing Query Cache Keys
A query cache key should represent every input that can change the result:

- Query or operation identifier.
- Normalized filter and sort parameters.
- Pagination cursor or page number.
- Tenant and authorization scope.
- Locale, currency, or feature flags when relevant.
- Schema or query version.

Avoid using raw, unbounded user input directly as a key.

## Example

`report:v3:tenant:42:range:2026-01-01_2026-01-31:currency:INR`

## Invalidation Options
- TTL-based expiration for data that can tolerate bounded staleness.
- Explicit invalidation after relevant writes.
- Versioned keys when a dataset changes.
- Event-driven invalidation for systems with reliable change events.

## Pagination and Permissions
Cache pages separately when page boundaries are part of the request. Ensure authorization filters are included in the cache identity or enforced before serving results. Never reuse a privileged result for an unprivileged caller.

## Risks
Query results can be large, expensive to serialize, and sensitive to small parameter differences. Apply size limits, normalize parameters, and monitor memory use and hit rates.

## Guidance
Cache only queries with meaningful reuse. For rapidly changing or highly personalized queries, caching may cost more than it saves.
