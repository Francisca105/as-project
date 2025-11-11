# ADD Iteration Plan for Google Drive Design

## System Context

**Design Purpose:** Create a scalable architecture for a cloud-based file storage and synchronization system, supporting 10M DAU with 500 PB of total storage.

**Identified Architectural Drivers:**
- **Functional:** File upload/download, multi-device synchronization, versioning, sharing, notifications
- **Quality Attributes:** Reliability (zero data loss), performance (fast synchronization), scalability, high availability
- **Constraints:** 10 GB file limit, mandatory encryption, web and mobile support
- **Concerns:** Efficient bandwidth usage, synchronization conflict management

---

## Iteration 2: Neque porro quisquam est qui dolorem ipsum quia dolor sit amet, consectetur

### Objective
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam rhoncus massa ac lectus laoreet, non lacinia diam mollis. Nunc sollicitudin faucibus vehicula.

### Selected Drivers
- **RF-01:** Mauris lacinia interdum urna
- **QA-01:** SPraesent ornare at augue id venenatis
- **QA-02:** Mauris elementum sagittis erat
- **Restriction:** Fusce efficitur augue vitae nulla tincidunt, vitae volutpat ex sollicitudin.

### Elements to Refine
Orci varius natoque penatibus et magnis dis parturient montes

### Selected Design Concepts
- **Pattern:** Duis eu eleifend purus

- **Pattern:** Donec dignissim auctor tellus
- **Scalability Tactic:** Resource Distribution

### Instantiation

**Modular Structure:**
```
- Donec dignissim auctor tellus
  - Mauris elementum sagittis erat
  - Curabitur vel egestas erat
- Mauris elementum sagittis
  - Auctor tellus donec dignissim 
  - Elementum sagittis
- Processing Layer Layer)
  - Donec dignissim auctor tellus
- Data Layer
  - Curabitur vel egestas erat
  - Donec dignissim auctor tellus (S3)
```

**Responsibilities:**
| Element | Responsibilities |
|---------|------------------|
| Lorem ipsum | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor |
| Incididunt | Incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam |
| Quis nostrud | Quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat |
| Duis aute | Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore |
| Eu fugiat | Eu fugiat nulla pariatur. Excepteur sint occaecat |

**Identified Interfaces:**
- Incididunt → Incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam |
- Quis nostrud → Quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat |
- Duis aute → Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore |
- Eu fugiat → Eu fugiat nulla pariatur. Excepteur sint occaecat |

### Design Decisions
1. **Lorem ipsum dolor sit amet:** Consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
2. **Ut enim ad minim veniam:** Quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
3. **Duis aute irure dolor:** In reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

**Rationale:** Sed lorem magna, convallis eget volutpat ut, viverra eu arcu. Nunc a bibendum purus. Praesent quis euismod lacus. Pellentesque vitae metus ut nulla malesuada gravida.

---

## Iteration 1: Basic Structure and Separation of Responsibilities

### Objective
Establish the high-level structure of the system, defining the main subsystems and their fundamental responsibilities.

### Selected Drivers
- **RF-01:** File upload and download
- **QA-01:** Scalability (10M DAU, 480 peak QPS)
- **QA-02:** Modifiability (web and mobile support)
- **Restriction:** Mandatory file encryption

### Elements to Refine
Complete system (initial context)

### Selected Design Concepts
- **Pattern:** Layered Architecture

- **Pattern:** Client-Server Separation
- **Scalability Tactic:** Resource Distribution

### Instantiation

**Modular Structure:**
```
- Client Layer
  - Web Application
  - Mobile Application
- Service Layer
  - API Servers (RESTful services)
  - Load Balancer
- Processing Layer Layer)
  - Block Servers (chunking, compression, encryption)
- Data Layer
  - Metadata Database
  - Cloud Storage (S3)
```

**Responsibilities:**
| Element | Responsibilities |
|---------|------------------|
| Client Layer | User interface, local session management, file change detection |
| API Servers | Authentication, metadata management, operation orchestration, requirements validation |
| Block Servers | File splitting into blocks, compression, encryption, upload to storage |
| Metadata DB | Persistence of information about users, files, versions, and blocks |
| Cloud Storage | Physical storage of file blocks |

**Identified Interfaces:**
- Client → API Server: HTTPS REST API
- API Server → Metadata DB: SQL queries
- Block Server → Cloud Storage: S3 API
- Client → Block Server: Binary upload/download protocol

### Design Decisions
1. **Separation between metadata and content:** Metadata in relational database, content in object storage to optimize cost and performance
2. **Load balancer:** To distribute load between API servers and allow horizontal scalability
3. **Dedicated block servers:** Isolate file processing logic (chunking, compression, encryption) for reuse across platforms

**Rationale:** The layered architecture facilitates modifiability and maintenance. Client-server separation allows independent scalability.

---
