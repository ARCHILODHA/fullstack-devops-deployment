# Backup Failure Handling

## Purpose
This document describes a consistent response when a scheduled or manual backup fails.

## Common Failure Causes
- Insufficient storage capacity.
- Network interruption or unavailable remote storage.
- Invalid credentials or expired access tokens.
- Database locks, unavailable services, or permission errors.
- Corrupted source data or backup software configuration issues.

## Response Workflow
1. **Detect:** Review job status, monitoring alerts, and logs.
2. **Classify:** Determine whether the failure affects a full, incremental, differential, or application-specific backup.
3. **Assess impact:** Identify the systems and recovery points at risk.
4. **Investigate:** Check logs, storage, connectivity, permissions, and source availability.
5. **Recover:** Correct the cause and rerun the job where safe.
6. **Verify:** Confirm the new backup is complete and readable.
7. **Escalate:** Notify the responsible owner if the issue remains unresolved or recovery coverage is at risk.

## Operational Priorities
Prioritize systems with strict recovery requirements and avoid assuming that a retry succeeded without checking its final status.

## Documentation
Record the failed job, error message, affected assets, start and end times, actions taken, escalation details, and final outcome.

## Prevention
Use capacity alerts, credential rotation procedures, dependency checks, retry policies, and regular restore tests to reduce repeat failures.
