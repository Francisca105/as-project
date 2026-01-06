# Round Plan

## Rational

I am keeping the existing plan from `ExpertDesignPlan-p1.md` as it is sound and aligns well with the ADD method. There have been no new requirements or indications of a "dead end" in the previous design execution that would necessitate a change in the plan's structure or the rollback to a previous round. The prompt implies starting a new design phase (p2) but the provided context (ExpertArchitecture-p1-r0) suggests we are at the beginning of the execution of Plan 1.

Therefore, this plan (Plan 2) will mirror Plan 1, confirming the strategy to proceed with the design.

- **Round 1** establishes the high-level structure.
- **Round 2** focuses on the complex synchronization logic.
- **Round 3** layers in security and sharing.
- **Round 4** hardens the system with availability and scalability tactics.

## Round 1

**Goal**: Establish the overall system structure, select the reference architecture, and instantiate core components to support basic file operations (Upload/Download) for web and mobile clients.

**Drivers to Address**:

- User Stories
  - US-1.1: Upload Files (P1)
  - US-1.2: Download Files (P1)

- Quality Attribute Scenarios
  - SC-001: User Base Growth (Horizontal Scaling capability) (P1)
  - PF-002: Peak Traffic Handling (Preliminary structural support) (P1)

- Constraints
  - C-3: Storage Infrastructure (Active data in S3) (P1)
  - C-8: Metadata Persistence (RDBMS) (P1)
  - C-4: Supported Platforms (Web & Mobile APIs) (P1)
  - C-9: Scalability and Performance (Horizontal scaling requirement) (P1)

## Round 2

**Goal**: Design the detailed mechanisms for efficient file synchronization, consistency, and performance optimization (Delta Sync, Block-level deduplication).

**Drivers to Address**:

- User Stories
  - US-2.1: Cross-Device Synchronization (P1)
  - US-2.2: Conflict Resolution (P1)

- Quality Attribute Scenarios
  - PF-001: Delta Sync Efficiency (P1)
  - PF-003: Real-Time Synchronization (Notification Service) (P2)
  - AV-004: Network Connection Drops (Resumable Uploads) (P2)

- Constraints
  - C-1: File Size Limit (10GB & Resumable support) (P1)
  - C-5: Consistency Model (Strong Consistency) (P1)
  - C-10: Synchronization and Conflict Management (P1)
  - C-11: Notification and Offline Support (P2)

## Round 3

**Goal**: Address security requirements (Encryption, Access Control), collaboration features (Sharing), and data lifecycle management (Cold Storage).

**Drivers to Address**:

- User Stories
  - US-4.1: Share Files (P1)
  - US-5.1: Data Encryption (P1)

- Quality Attribute Scenarios
  - SE-001: Data Encryption at Rest (P1)
  - SE-002: Secure Transmission (P1)
  - SE-003: Access Control (P1)
  - SE-004: Access Revocation (P1)
  - SC-002: Storage Capacity Expansion (Lifecycle to Glacier) (P1)

- Constraints
  - C-2: Communication Standards (Encryption) (P1)
  - C-3: Storage Infrastructure (Inactive data to Glacier) (P1)
  - C-6: Security (Auth/HTTPS) (P1)

## Round 4

**Goal**: Design tactics for specific availability failure modes and redundancy for the elements identified in rounds 1-3.

**Drivers to Address**:

- User Stories
  - US-1.1 & US-1.2 (Ensuring these remain available under fault conditions)

- Quality Attribute Scenarios
  - AV-001: Storage Server Region Outage (P1)
  - AV-002: Load Balancer Failure (P1)
  - AV-003: Metadata Database Node Failure (P1)
  - SC-001: User Base Growth (P1)
  - SC-002: Storage Capacity Expansion (P1)
  - PF-002: Peak Traffic Handling (P2)

- Constraints
  - C-7: Availability and Reliability (Data loss unacceptable) (P1)

## Notes

1. While "Notifications" (US-4.2) is technically P2, the architectural components required for it (Notification Service) are addressed in Round 2 because they are integral to the synchronization mechanism (US-2.1).
2. The specific database sharding strategy is part of Round 1's structural decisions to satisfy SC-001, but the failover mechanics of that DB are refined in Round 4.
