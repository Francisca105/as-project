# Project Requirement Priorities

| ID                              | Requirement/Scenario | Priority | Rational                                                                           |
|:--------------------------------|:---------------------| :--- |:-----------------------------------------------------------------------------------|
| **User Stories**                |                      |      |                                                                                    |
| US-1.1                          | Upload Files         | **P1** | Core functionality defined in the design scope. Without uploads, the system has no utility. Constrained by C-1 (10GB limit). |
| US-1.2                          | Download Files       | **P1** | Core functionality defined in the design scope. Essential for data retrieval and usage. |
| US-1.3                          | Organize Files       | **P2** | Important for usability and data management, but secondary to the fundamental ability to store and retrieve files securely. |
| US-2.1                          | Cross-Device Synchronization | **P1** | A primary feature of the system ("file storage and synchronization service"). Critical for user experience across devices (Constraint C-4). |
| US-2.2                          | Conflict Resolution  | **P1** | Essential for data integrity in a synchronization system. Constraint C-10 mandates a strategy (first-write-wins) and resolution mechanism. |
| US-3.1                          | View File Revisions  | **P2** | Explicitly listed in the design scope. Supports data recovery and version control, but less critical than current file access. |
| US-3.2                          | Restore Previous Versions | **P2** | Complements US-3.1. Allows users to act on revision history to recover from accidental changes. |
| US-4.1                          | Share Files          | **P1** | Key collaboration feature defined in the design scope. Differentiates the product from simple backup solutions. |
| US-4.2                          | Activity Notifications | **P2** | Listed in design scope. Enhances collaboration awareness, but the system functions fundamentally without real-time alerts. |
| US-5.1                          | Data Encryption      | **P1** | Mandated by Constraint C-2 and C-6. Critical for security and privacy in a cloud environment. |
| **Quality Attribute Scenarios** |                      |      |                                                                                    |
| QAS-001 (Avail)                 | Storage Server Region Outage | **P1** | Constraint C-7 states data loss is unacceptable and requires replication. Essential for durability and availability. |
| QAS-002 (Avail)                 | Load Balancer Failure | **P1** | Constraint C-7 requires high availability despite partial failures. Single points of failure must be avoided. |
| QAS-003 (Avail)                 | Metadata Database Node Failure | **P1** | Critical for system uptime. Metadata is the "brain" of the system; if down, files are inaccessible (Constraint C-8). |
| QAS-004 (Avail)                 | Network Connection Drops | **P1** | Constraint C-1 and C-10 require resumable uploads. Essential for large files (up to 10GB) and mobile users. |
| QAS-005 (Perf)                  | Delta Sync Efficiency | **P1** | Constraint C-9 and C-10 require efficient bandwidth usage. Critical for sync speed and mobile data costs. |
| QAS-006 (Perf)                  | Peak Traffic Handling | **P1** | Constraint C-9 requires scaling to 10M DAU. System must handle peak loads (480 QPS) without degradation. |
| QAS-007 (Perf)                  | Real-Time Synchronization | **P2** | "Fast sync speed" is required, but "real-time" is a target. Slight delays are acceptable compared to data loss or corruption. |
| QAS-008 (Scal)                  | User Base Growth     | **P1** | Constraint C-9 mandates support for 50M users. Architecture must allow horizontal scaling of web/API servers. |
| QAS-009 (Scal)                  | Storage Capacity Expansion | **P1** | Constraint C-3 and C-9. Managing 500PB of data requires automated lifecycle management (Cold Storage) and sharding. |
| QAS-010 (Scal)                  | New User Registration | **P2** | Important for growth, but existing user service stability (QAS-006/008) takes precedence for the architect. |
| QAS-011 (Sec)                   | Data Encryption at Rest | **P1** | Constraint C-2. Non-negotiable security requirement for cloud storage to protect against physical compromise. |
| QAS-012 (Sec)                   | Secure Transmission  | **P1** | Constraint C-6. HTTPS/SSL is mandatory for all communications to prevent Man-in-the-Middle attacks. |
| QAS-013 (Sec)                   | Access Control       | **P1** | Constraint C-6 implies authentication. ACLs are fundamental to the "Share Files" feature and data privacy. |
| QAS-014 (Sec)                   | Access Revocation    | **P2** | Necessary for security, but immediate propagation (cache invalidation) is complex and slightly lower priority than initial access control. |
| QAS-015 (Usa)                   | Conflict Resolution UI | **P1** | Directly supports US-2.2. Users must be able to resolve conflicts to continue working without data loss. |
| QAS-016 (Usa)                   | Upload Progress Feedback | **P2** | Good UX for large files (10GB), prevents user confusion, but not a functional blocker for the backend architecture. |
| QAS-017 (Usa)                   | File List Navigation | **P2** | Drag and drop is explicitly mentioned in the case study as a feature, improving usability for file uploads. |