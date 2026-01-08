# Round 2: Core Mechanics - Synchronization and Performance

## Step 1: Review Inputs

### Design Purpose

The purpose of this round is to design the detailed mechanisms for efficient file synchronization, consistency, and performance optimization. This involves defining how files are processed, how changes are propagated to devices, and how conflicts are resolved (Delta Sync, Block-Level Deduplication).

**Primary Functional Requirements (User Stories)**

* **US-2.1: Cross-Device Synchronization (P1)**: Changes on one device must propagate automatically to others.
* **US-2.2: Conflict Resolution (P1)**: Detection and resolution options for concurrent modifications.
* **US-1.1: Upload Files (P1)**: Refinement for Resumable Uploads (supporting C-1).

**Primary Quality Attribute Scenarios**

* **PF-001: Delta Sync Efficiency (P1)**: Only modified blocks are transferred to save bandwidth.
* **PF-003: Real-Time Synchronization (P2)**: Users are notified of changes in "near real-time" (via Notification Service).
* **AV-004: Network Connection Drops (P2)**: Support for resumable uploads prevents data loss and frustration on poor networks.

**Constraints**

* **C-1: File Size Limit (10GB)**.
* **C-5: Consistency Model**: Strong consistency is required.
* **C-10: Synchronization and Conflict Management**: Must support delta sync and conflict detection.
* **C-11: Notification and Offline Support**: Requires a mechanism for pushing updates (Long Polling recommended by case study).

### Existing Architecture

The current architecture (Round 1) establishes:

* **Modules**: Client, API Service, Block Service, Data Access.
* **Runtime**: Load Balancer -> API Servers / Block Servers -> Metadata DB / S3.
* **Deployment**: AWS (EC2, RDS, S3).

## Step 2: Establish Iteration Goal by Selecting Drivers

### Iteration Goal

The goal of this iteration is to define the **Synchronization Pipeline**. We need to move from the high-level concept of "uploading files" (Round 1) to the specific mechanics of keeping multiple devices in sync efficiently. This involves detailing how files are broken down, how changes are detected, how users are notified, and how conflicts are managed.

### Selected Drivers

* **US-2.1 (Cross-Device Sync)** & **PF-001 (Delta Sync)**: These are the primary functional and performance drivers. We must design the "Block-level" sync mechanism.
* **US-2.2 (Conflict Resolution) & C-10**: The system must detect when two clients update the same file and provide a way to resolve it (Last-Write-Wins vs. Keep Both).
* **C-11 (Notification)**: We need to define the "trigger" for sync. Long polling is suggested by the case study.
* **US-1.1 (Resumable Uploads)**: Large files (10GB) require a robust upload mechanism that can be paused/resumed, which shares mechanics with block-based delta sync.

## Step 3: Choose One or More Elements of the System to Refine

To implement the synchronization pipeline, we must refine the following elements identified in Round 1:

1. **Client Module**: This needs significant expansion. It isn't just a UI; it needs a "Sync Engine" responsible for monitoring the file system, calculating file checksums/hashes, chunking files, and managing the upload/download queue.
2. **Block Service Module**: Needs to be refined to handle individual block operations (check existence, upload, retrieve) rather than just "file" operations.
3. **API Service Module**: Needs to handle the "commit" phase of a synchronization, ensuring atomic updates to file metadata and detecting conflicts.
4. **Notification Service**: A new internal element (hinted at in Round 1 context but not detailed) is required to manage the connection state with online clients and trigger updates.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

### Design Decisions & Rationales

| Driver                         | Design Concept                                             | Rationale                                                                                                                                                                                                                                                                                                                      |
| :----------------------------- | :--------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PF-001 (Delta Sync)**  | **Fixed-Size Chunking (Block-Level De-duplication)** | Breaking files into fixed-size blocks (e.g., 4MB) allows the system to identify changed parts of a file by hashing them. If a user modifies the end of a 1GB file, only the last block changes hash. This also naturally supports**Resumable Uploads (US-1.1)**: if the network fails, we only retry the missing blocks. |
| **US-2.1 (Sync)**        | **Content Addressable Storage (CAS)**                | Blocks are stored in S3 using their hash (SHA-256) as the key. This automatically achieves global de-duplication (if two users have the exact same file/block, we only store it once).                                                                                                                                         |
| **US-2.2 (Conflict)**    | **Optimistic Concurrency Control (Versioning)**      | The Metadata DB will store a `version` number for each file. Clients send the "base version" they are modifying. If `current_db_version != client_base_version`, the server rejects the update (Conflict).                                                                                                                 |
| **C-11 (Notifications)** | **Long Polling**                                     | As recommended by the case study constraints. WebSockets are overdrive for occasional file updates. Long Polling maintains an open connection that the server only responds to when an event occurs, minimizing latency without the complexity of full bi-directional socket management.                                       |
| **US-2.1 (Sync Flow)**   | **Two-Phase Commit Sync**                            | 1.**Prepare/Upload**: Client uploads new blocks to Block Server (or verifies they exist). `<br>` 2. **Commit**: Client tells API Server "Update File X to Version Y using this list of Block Hashes". This ensures metadata is only updated once all data is safely in S3.                                       |

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. Refined Data Model (Metadata)

To support block-level deduplication and versioning, the database schema needs specific tables.

* `files`: Stores current state.
  * `id`: UUID
  * `name`: String
  * `latest_version`: Integer
  * `is_deleted`: Boolean
* `file_versions`: Stores history for **US-3.1**.
  * `id`: UUID
  * `file_id`: UUID
  * `version_num`: Integer
  * `device_id`: UUID (to track source)
* `blocks`: Global catalog of unique blocks for **PF-001**.
  * `hash`: String (SHA-256) - Primary Key
  * `size`: Integer (Bytes)
* `block_sequence`: Maps version to blocks.
  * `version_id`: UUID
  * `block_hash`: String
  * `order_index`: Integer

### 2. Component Refinement

* **Client Module - Sync Engine**:
  * **FileWatcher**: Listens to OS file system events.
  * **Chunker**: Splits large files into fixed-size 4MB blocks.
  * **Hasher**: Computes SHA-256 for blocks.
  * **ConflictHandler**: Compares local version vs server version.
* **Notification Service**:
  * **ConnectionManager**: Maintains open HTTP connections (Long Polling) mapping `user_id` to `response_object`.
  * **EventConsumer**: Listens to internal events (Redis/MessageQueue) from API Servers about file updates.

### 3. API Interfaces (New & Updated)

#### Block Service API

* `POST /blocks/check_existence`:
  * **Input**: List of block hashes `['hash1', 'hash2']`.
  * **Output**: List of missing hashes `['hash2']`.
  * **Purpose**: **PF-001** - Prevents uploading meaningful data if it already exists (Data Deduplication).

#### Metadata API

* `POST /files/commit`:
  * **Input**: `{ file_id, base_version, new_block_hashes: ['hashA', 'hashB'] }`
  * **Output**: `{ version: 20 }` or `409 Conflict`.
  * **Purpose**: **US-2.1** - Finalizes the sync. Atomic update of version and block mapping.

#### Notification API

* `GET /notifications/poll`:
  * **Input**: `cursor` (timestamp of last event received).
  * **Behavior**: Blocks request for 60s or until event occurs.
  * **Purpose**: **C-11** - Real-time updates.

## Step 6: Sketch Views and Record Design Decisions

### Sequence Diagram: Delta Synchronization (Happy Path)

```mermaid
sequenceDiagram
    participant Client
    participant BlockSvc as Block Service
    participant APISvc as API Service
    participant DB as Metadata DB
    participant S3

    Note right of Client: User saves file (100MB)
    Client->>Client: Chunk File (25 blocks)
    Client->>Client: Compute Hashes
  
    Client->>BlockSvc: POST /blocks/check_existence (All Hashes)
    BlockSvc->>DB: Check Block Table
    DB-->>BlockSvc: Result
    BlockSvc-->>Client: Missing: [Hash5, Hash20] (Only 2 changed!)

    loop For each missing block
        Client->>BlockSvc: PUT /blocks/{hash} (Payload)
        BlockSvc->>S3: PutObject(hash)
        S3-->>BlockSvc: OK
        BlockSvc->>DB: INSERT INTO blocks (hash)
        BlockSvc-->>Client: OK
    end

    Client->>APISvc: POST /files/commit (ID, new_hashes[])
    APISvc->>DB: Transaction Start
    APISvc->>DB: Verify base_version == current_version
    APISvc->>DB: INSERT file_version (v+1)
    APISvc->>DB: INSERT block_sequence
    APISvc->>DB: UPDATE files SET latest_version = v+1
    APISvc->>DB: Transaction Commit
    APISvc-->>Client: 200 OK (New Version)
```

### Design Decisions Record

1. **Fixed-Size Chunking vs Rolling Hash**: Chosen **Fixed-Size (4MB)** for simplicity in implementation and alignment with S3 multipart upload boundaries, accepting slightly lower deduplication efficiency than rolling hash (rsync) for inserts/deletes in the middle of files.
2. **Separate Block/Metadata Flow**: Decoupling the data upload (heavy) from the metadata commit (light, transactional) allows the system to handle messy network failures gracefully (resume just the data part) without locking database transactions for long periods.
3. **Long Polling for Notifications**: Chosen over WebSockets to reduce load balancer complexity (sticky sessions not strictly required if state is simple) and because file system events are "bursty" but infrequent compared to chat applications.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal

### Analysis of the Design against Drivers

| Driver                        | Satisfied?    | Analysis                                                                                                                                                                                                                   |
| :---------------------------- | :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **US-2.1 (Sync)**       | **YES** | The separation of heavy block processing from lightweight metadata updates allows efficient sync. The client "Sync Engine" logic handles the complexity of detection.                                                      |
| **PF-001 (Delta Sync)** | **YES** | Fixed-size chunking and hash comparison ensure only changed parts of files are transmitted. Dedup at the block level reduces storage and bandwidth.                                                                        |
| **US-2.2 (Conflict)**   | **YES** | Optimistic locking (version numbers) prevents data corruption. If the server sees `base_version < current_version`, it rejects the commit, forcing the client to "Resolve Conflict" (download latest -> merge -> retry). |
| **C-11 (Notification)** | **YES** | The Notification Service provides the trigger. By decoupling it from the API server, we keep the main request path stateless. Long polling ensures timely updates without polling overhead.                                |
| **US-1.1 (Resumable)**  | **YES** | Since uploads are broken into blocks, a network failure just means retrying the failed block PUT requests. The final "Commit" is small and likely to succeed.                                                              |

### Conclusion

The iteration goal of defining the **Synchronization Pipeline** has been achieved. The mechanics for delta sync, conflict resolution, and notifications are now structurally defined. No further iterations are required for Round 2.
