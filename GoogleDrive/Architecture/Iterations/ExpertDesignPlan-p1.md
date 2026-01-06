# Round Plan

## Rational

The design process is divided into four rounds following the Attribute-Driven Design (ADD) methodology to progressively refine the architecture from high-level structure to specific quality attribute tactics.

1. **Round 1** focuses on the **Reference Architecture and Core Structural Decisions** and the most basic functionality (Upload/Download) taking into account the primary technological constraints (Cloud Storage, RDBMS). The primary goal is to establish the system context and decomposition into major subsystems (Web, API, Storage, Database) to support the fundamental business requirement of storing and retrieving files. This lays the foundation for all other attributes.
2. **Round 2** addresses the **Core Mechanics of "Drive" functionality: Synchronization and Performance**. Since this is a file synchronization service, the logic for delta sync, consistency models, and handling large files is architecturally significant and must be designed early to ensure the system meets performance expectations (bandwidth, speed) and device synchronization requirements.
3. **Round 3** focuses on **Security, Collaboration, and Data Lifecycle**. Once the data flow is established, mechanisms for securing it (encryption, access control) and managing its growth (collaboration features, cold storage archiving) must be layered in. These features cut across the previously defined modules and require specific mechanisms for access control and encryption.
4. **Round 4** is dedicated to **High Availability (HA), Scalability and Fault Tolerance**. As per ADD best practices, specific failure modes (e.g., database node crash, region outage) are best addressed once the specific elements (Database, Block Servers, etc.) have been identified and defined in previous rounds.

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
