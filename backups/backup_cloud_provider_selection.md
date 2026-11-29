# Cloud Backup Provider Selection

## Purpose
This guide provides criteria for evaluating cloud services used to store backup data. It does not recommend a specific provider.

## Evaluation Criteria
- **Durability and availability:** Review published service commitments and architecture.
- **Security:** Assess encryption, identity controls, audit logs, and private connectivity.
- **Immutability:** Check whether retention lock or object-lock features meet requirements.
- **Recovery options:** Evaluate restore methods, regional choices, and data retrieval times.
- **Cost:** Include storage, requests, retrieval, transfer, and early-deletion charges.
- **Compliance:** Confirm that available regions and contractual terms meet organizational obligations.
- **Integration:** Check compatibility with existing backup tools and workloads.

## Proof of Concept
Test a representative workload. Measure upload time, restore time, costs, access-control behavior, and recovery from an isolated environment.

## Decision Process
Document mandatory requirements, compare providers against the same criteria, identify risks, and obtain security and operational approval before migration.

## Ongoing Review
Reassess costs, service changes, access policies, and recovery performance periodically.
