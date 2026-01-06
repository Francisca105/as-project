# Round Plan

## Rational

The design process is divided into four rounds to progressively refine the architecture from a high-level structure to detailed handling of quality attributes.
- **Round 1** focuses on the foundational structure (Reference Architecture) and the most basic functionality (Upload/Download) taking into account the primary technological constraints (Cloud Storage, RDBMS). This establishes the "skeleton" of the system.
- **Round 2** addresses the core complexity of a file storage system: Synchronization and Consistency. This involves designing the mechanisms for data transfer (delta sync) and conflict management, which are critical for performance and user experience.
- **Round 3** integrates Security and Sharing capabilities. These features cut across the previously defined modules and require specific mechanisms for access control and encryption.
- **Round 4** focuses on Availability and Scalability. As faults and bottlenecks can only be fully identified once the system elements are defined, this round refines the architecture to ensure resilience (handling outages) and elasticity (handling growth).

## Round 1

**Goal**: Establish the overall system structure and support core file operations (Upload/Download).

**Drivers to Address**:

- User Stories
  - US-1.1: Upload Files
  - US-1.2: Download Files

- Quality Attribute Scenarios
  - NA (Focus on functionality first)

- Constraints
  - C-3: Storage Infrastructure (S3)
  - C-8: Metadata Persistence (RDBMS)
  - C-4: Supported Platforms
  - C-9: Scalability (Horizontal scaling foundation)

## Round 2

**Goal**: Design the synchronization mechanism and block management to ensure consistency and performance.

**Drivers to Address**:

- User Stories
  - US-2.1: Cross-Device Synchronization
  - US-2.2: Conflict Resolution

- Quality Attribute Scenarios
  - PF-001: Delta Sync Efficiency

- Constraints
  - C-1: File Size Limit
  - C-5: Consistency Model
  - C-10: Synchronization and Conflict Mgmt

## Round 3

**Goal**: Incorporate security mechanisms and sharing logic.

**Drivers to Address**:

- User Stories
  - US-4.1: Share Files
  - US-5.1: Data Encryption

- Quality Attribute Scenarios
  - SE-001: Data Encryption at Rest
  - SE-002: Secure Transmission
  - SE-003: Access Control

- Constraints
  - C-2: Communication Standards
  - C-6: Security (Auth/HTTPS)

## Round 4

**Goal**: Refine the architecture for High Availability and Scalability.

**Drivers to Address**:

- User Stories
  - NA (Non-functional focus)

- Quality Attribute Scenarios
  - AV-001: Storage Server Region Outage
  - AV-002: Load Balancer Failure
  - AV-003: Metadata Database Node Failure
  - PF-002: Peak Traffic Handling
  - SC-001: User Base Growth
  - SC-002: Storage Capacity Expansion

- Constraints
  - C-7: Availability and Reliability
