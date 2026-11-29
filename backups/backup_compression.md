# Backup Compression

## Purpose
Compression reduces the size of backup data before it is stored or transferred.

## Benefits
- Uses less storage for compressible data.
- May reduce network transfer time and bandwidth consumption.
- Can lower storage costs.

## Trade-offs
Compression requires CPU resources and may increase backup duration. Highly compressed formats, media files, and already-encrypted data may show little additional reduction.

## Choosing a Method
Consider the data type, available CPU, network bandwidth, storage price, and required backup window. Benchmark representative data before selecting a compression level.

## Recommended Workflow
1. Identify the data sets that benefit from compression.
2. Compare backup duration and output size at candidate settings.
3. Check the impact on restore time.
4. Select a setting that meets the backup window and recovery objectives.
5. Monitor results after deployment.

## Security
Compression is not encryption. Sensitive backup data must still be protected with appropriate encryption and access controls.

## Metrics
Record source size, compressed size, compression ratio, processing time, and restore performance.
