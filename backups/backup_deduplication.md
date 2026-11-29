# Backup Deduplication

## Overview
Deduplication reduces backup storage consumption by identifying and storing repeated data only once, while preserving the ability to reconstruct each backup.

## How It Works
A deduplication system divides data into blocks or chunks, calculates identifiers for those chunks, and checks whether matching content is already stored. New unique chunks are written; repeated chunks are referenced.

## Benefits
- Reduces storage requirements.
- Can lower storage and transfer costs.
- Helps retain more recovery points within a fixed capacity.

## Considerations
- Deduplication consumes processing and memory resources.
- Small or encrypted files may provide limited deduplication opportunities.
- Corruption in shared data structures can affect multiple backup sets.
- Restore performance depends on the product and storage design.

## Best Practices
- Measure the actual deduplication ratio rather than relying on estimates.
- Monitor the deduplication store and its metadata.
- Protect deduplication indexes and configuration.
- Test restores from deduplicated backups.
- Include capacity for metadata, growth, and maintenance operations.

## Metrics
Track logical data size, physical storage used, deduplication ratio, ingest rate, and restore throughput.
