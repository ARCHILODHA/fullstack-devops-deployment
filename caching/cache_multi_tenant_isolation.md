# Cache Multi-Tenant Isolation

## Overview
In a multi-tenant application, multiple customers share infrastructure. Cache design must prevent one tenant from reading another tenant's data and should avoid noisy-neighbor resource problems.

## Key Design Rules

### Include Tenant Identity in Keys
Use a stable tenant identifier as part of every tenant-scoped key.

Example:

`tenant:{tenant_id}:user:{user_id}:profile`

Never rely only on a user-supplied display name or an identifier that is not globally unique.

### Enforce Authorization Before Returning Data
A cache hit must not bypass authorization. Validate that the requesting principal is permitted to access the tenant and resource before returning the cached value.

### Separate Shared and Tenant-Specific Data
Global reference data can use shared keys. Customer-specific settings, records, and reports should use tenant-scoped keys.

## Resource Isolation
- Set per-tenant quotas where supported.
- Monitor memory and request rates by tenant.
- Apply limits to expensive cache operations.
- Consider separate cache instances or namespaces for high-isolation customers.
- Prevent one tenant from evicting critical entries used by others.

## Invalidation
Tenant deletion, account suspension, or permission changes may require invalidating related entries. Maintain a clear mapping between tenant lifecycle events and cache namespaces.

## Testing
Test attempts to access another tenant's key, tenant ID substitution, permission changes, and cache-key collisions. Treat cache isolation as a security boundary, not merely a naming convention.
