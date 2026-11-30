# Cache Serialization Formats

## Overview
Serialization converts application objects into a format that can be stored in a cache and reconstructed later. The format affects performance, memory use, compatibility, and security.

## Common Formats

### JSON
- Human-readable and widely supported.
- Convenient across languages.
- Often larger and slower to parse than binary formats.

### MessagePack
- Compact binary representation with broad language support.
- Useful when smaller payloads are desirable.
- Requires compatible encoders and decoders.

### Protocol Buffers
- Schema-based binary format.
- Efficient and suitable for strongly defined contracts.
- Schema evolution must be managed carefully.

### Language-Native Serialization
Some languages provide native object serialization.

- Convenient within a single runtime.
- May be unsafe for untrusted input.
- Can create compatibility problems across language or version changes.

## Compatibility Practices
- Include a schema or format version in stored values.
- Support a controlled migration path when changing formats.
- Avoid relying on unstable internal class layouts.
- Test old and new application versions during rolling deployments.

## Security
Do not deserialize untrusted data using unsafe object-deserialization mechanisms. Validate payload size and structure, and use authenticated transport and access controls.

## Choosing a Format
Choose JSON for simplicity and interoperability, and a schema-based binary format when payload size, throughput, or strict contracts justify the extra tooling.
