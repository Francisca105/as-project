# Architecture Document

## Table of Contents

1. [Introduction](#1-introduction)
2. [Context Diagram](#2-context-diagram)
3. [Architectural Drivers](#3-architectural-drivers)
   - [User Story Priorities](#user-story-priorities)
   - [Quality Attribute Scenario Priorities](#quality-attribute-scenario-priorities)
   - [Architectural Constraints](#architectural-constraints-priorities)
4. [Views of the module viewtype](#4-views-of-the-module-viewtype)
   - [Decomposition View](#decomposition-view)
   - [Other Module Views](#other-module-views)
5. [Views of the component-and-connector viewtype](#5-views-of-the-component-and-connector-viewtype)
   - [Component-and-Connector View](#component-and-connector-view)
   - [Other component-and-connector views](#other-component-and-connector-views)
6. [Views of the allocation viewtype](#6-views-of-the-allocation-viewtype)
   - [Deployment view](#deployment-view)
   - [Work Assignemnt view](#work-assignment-view)
   - [Install view](#install-view)
7. [Sequence Diagrams](#7-sequence-diagrams)
   - [High Priority User Stories](#high-priority-user-stories)
   - [High Priority Quality Attribute Scenarios](#high-priority-quality-attribute-scenarios)
8. [Interfaces](#8-interfaces)
9. [Design Decisions](#9-design-decisions)

## 1. Introduction

This document provides a comprehensive architectural overview of the "Google Drive-like" File Storage and Synchronization System. It documents the architectural decisions, structures, and behaviors designed to meet the specified functional requirements, quality attributes, and constraints.

The purpose of this document is to serve as the primary reference for the system's architecture, guiding the development team during implementation and providing stakeholders with a clear understanding of how high-priority drivers—such as availability, scalability (supporting 10M DAU), and security—are addressed. The architecture follows the Attribute-Driven Design (ADD) method and is documented using views as described in *Documenting Software Architectures: Views and Beyond*.

## 2. Context Diagram

The following diagram represents the System Context. It illustrates the boundaries of the Cloud File Storage System and its interactions with external entities. The system interacts with **Registered Users** (via web and mobile clients) for file operations, relies on a **Cloud Storage Provider** (like S3) for active data persistence, a **Cold Storage Provider** (like Glacier) for archiving, and a **Push Notification Gateway** to alert mobile clients of updates.

```mermaid
graph TD
    subgraph "Case Study System"
        System[Cloud File Storage System]
    end

    subgraph "External Actors"
        User[Registered User]
        CloudStorage[Cloud Storage Provider]
        ColdStorage[Cold Storage Provider]
        PushGateway[Push Notification Gateway]
    end

    User -->|Uploads, downloads, syncs, and shares files| System
    System -->|Stores and retrieves encrypted file blocks| CloudStorage
    System -->|Archives inactive data and old versions| ColdStorage
    System -->|Delivers mobile alerts| PushGateway
    PushGateway -->|Delivers Notifications| User
```

### External Actors

| Actor                               | Description                                                                                                                                                                           |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Registered User**           | The primary human actor who has an account on the platform. They interact with the system via web or mobile applications to upload, download, organize, synchronize, and share files. |
| **Cloud Storage Provider**    | An external infrastructure service (e.g., Amazon S3) responsible for the persistent storage of encrypted file blocks. It provides high durability availability.                       |
| **Cold Storage Provider**     | An external service (e.g., Amazon S3 Glacier) used for cost-effective storage of inactive data or older file versions to optimize costs.                                              |
| **Push Notification Gateway** | An external service (e.g., Firebase, APNS) used to deliver real-time notifications to the user's mobile devices regarding shared file activities or updates.                          |

## 3. Architectural Drivers

### User Story Priorities

| ID     | User Story Name              | Description                                                               | Priority     |
| ------ | ---------------------------- | ------------------------------------------------------------------------- | ------------ |
| US-1.1 | Upload Files                 | Users can upload files (up to 10GB) via drag & drop or selection.         | **P1** |
| US-1.2 | Download Files               | Users can retrieve stored files securely.                                 | **P1** |
| US-2.1 | Cross-Device Synchronization | Changes on one device propagate to others automatically using delta sync. | **P1** |
| US-2.2 | Conflict Resolution          | Users are informed of concurrent mods and can resolve conflicts.          | **P1** |
| US-4.1 | Share Files                  | Users can grant access rights to specific other users.                    | **P1** |
| US-5.1 | Data Encryption              | Files are encrypted before being stored and decrypted upon download.      | **P1** |

### Quality Attribute Scenario Priorities

| ID     | Scenario Name                  | Description                                                                   | Priority     |
| ------ | ------------------------------ | ----------------------------------------------------------------------------- | ------------ |
| AV-001 | Storage Server Region Outage   | Complete outage in one storage region; failover to replica with 0% data loss. | **P1** |
| AV-002 | Load Balancer Failure          | Primary LB stops responding; secondary takes over in < 5s.                    | **P1** |
| AV-003 | Metadata Database Node Failure | Node crash; failover to replica with 0% data loss.                            | **P1** |
| PF-001 | Delta Sync Efficiency          | Upload only modified blocks for large files to save bandwidth.                | **P1** |
| PF-002 | Peak Traffic Handling          | Handle 480 QPS (10M DAU) without latency degradation.                         | **P1** |
| SC-001 | User Base Growth               | Scale horizontally (web servers) to support growth from 10M to 15M DAU.       | **P1** |
| SC-002 | Storage Capacity Expansion     | Auto-move inactive data to cold storage when approaching capacity (500PB).    | **P1** |
| SE-001 | Data Encryption at Rest        | Attacker gaining physical access cannot read stored files.                    | **P1** |
| SE-002 | Secure Transmission            | All traffic encrypted via HTTPS/SSL.                                          | **P1** |
| SE-003 | Access Control                 | Users can only access files they are authorized for (ACL check).              | **P1** |
| SE-004 | Access Revocation              | Revoked access stops recipient from viewing/downloading immediately.          | **P1** |

### Architectural Constraints Priorities

| ID   | Constraint          | Description                                            | Priority     |
| ---- | ------------------- | ------------------------------------------------------ | ------------ |
| C-1  | File Size Limit     | Individual uploads must not exceed 10 GB.              | **P1** |
| C-2  | Encryption          | All data encrypted in transit (SSL) and at rest.       | **P1** |
| C-3  | Cloud Storage       | Active data in S3; Inactive data in Glacier.           | **P1** |
| C-4  | Supported Platforms | Support for Web and Mobile clients.                    | **P1** |
| C-5  | Consistency Model   | Strong consistency required.                           | **P1** |
| C-6  | Security            | Auth required; HTTPS mandatory.                        | **P1** |
| C-7  | Reliability         | Data loss is unacceptable; high availability required. | **P1** |
| C-8  | Metadata Database   | Must use ACID-compliant RDBMS.                         | **P1** |
| C-9  | Scalability         | Must scale to 50M total users / 10M DAU.               | **P1** |
| C-10 | Sync Logic          | Delta sync and resumable uploads required.             | **P1** |

## 4. Views of the module viewtype

### Decomposition View

*(Diagrams to be added in future rounds)*

#### Modules Responsibilities

| Module | Responsibilities |
| ------ | ---------------- |
|        | -                |
|        | -                |

### Other Module Views

*(To be added)*

## 5. Views of the component-and-connector viewtype

### Component-and-Connector View

*(Diagrams to be added in future rounds)*

#### Component-and-connector Responsibilities

| Component-and-Connector | Responsibilities | Architectural Style |
| ----------------------- | ---------------- | ------------------- |
|                         | -                | -                   |
|                         | -                | -                   |

### Other component-and-connector views

*(To be added)*

## 6. Views of the allocation viewtype

### Deployment view

*(Diagrams to be added in future rounds)*

#### Deployment

| Software Element | Required | Environmental element | Provided |
| ---------------- | -------- | --------------------- | -------- |
| -                | -        | -                     | -        |

### Work Assignment view

*(Diagrams to be added in future rounds)*

#### Work Assignment

| Software Element | Required | Environmental element | Provided |
| ---------------- | -------- | --------------------- | -------- |
| -                | -        | -                     | -        |

### Install view

*(Diagrams to be added in future rounds)*

#### Install

| Software Element | Required | Environmental element | Provided |
| ---------------- | -------- | --------------------- | -------- |
| -                | -        | -                     | -        |

## 7. Sequence Diagrams

### High Priority User Stories

#### US-1.1: Upload Files

```mermaid
sequenceDiagram
```

#### US-2.2: Conflict Resolution

```mermaid
sequenceDiagram
```

### High Priority Quality Attribute Scenarios

#### SC-001: User Base Growth (Horizontal Scaling)

```mermaid
sequenceDiagram
```

#### PF-002: Peak Traffic Handling

```mermaid
sequenceDiagram
```

## 8. Interfaces

*(To be added in future rounds)*

## 9. Design Decisions

| Driver | Decision | Rationale | Alternatives and trade-off |
| ------ | -------- | --------- | -------------------------- |
| -      | -        | -         | -                          |
| -      | -        | -         | -                          |
