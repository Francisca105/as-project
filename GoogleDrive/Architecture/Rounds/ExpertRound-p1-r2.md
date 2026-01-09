# Round 2: Core Mechanics - Synchronization and Performance

## Step 1: Review Inputs

### Design Purpose

The purpose of this round is to design the detailed mechanisms for efficient file synchronization, consistency, and performance optimization. This involves defining how files are processed, how changes are propagated to devices, and how conflicts are resolved (Delta Sync, Block-Level Deduplication).

**Primary Functional Requirements (User Stories)**

* **US-2.1: Cross-Device Synchronization (P1)** - Changes on one device must propagate automatically to others using delta sync.
* **US-2.2: Conflict Resolution (P1)** - Users are informed of concurrent modifications and can resolve conflicts.
* **US-1.1: Upload Files (P1)** - Refinement for Resumable Uploads (supporting C-1).

**Primary Quality Attribute Scenarios**

* **PF-001: Delta Sync Efficiency (P1)** - Only modified blocks are transferred to save bandwidth.
* **PF-003: Real-Time Synchronization (P2)** - Users are notified of changes in "near real-time" (via Notification Service) within seconds.
* **AV-004: Network Connection Drops (P2)** - Support for resumable uploads prevents data loss and frustration on poor networks.

**Constraints**

* **C-1: File Size Limit (10GB)**.
* **C-5: Consistency Model** - Strong consistency is required.
* **C-10: Synchronization and Conflict Management** - Must support delta sync and conflict detection.
* **C-11: Notification and Offline Support** - Requires a mechanism for pushing updates (Long Polling recommended by case study).

## Step 2: Establish Goal for the Iteration by Selecting Drivers

### Iteration Goal

**Iteration Goal**: define the **Synchronization Pipeline**. We need to move from the high-level concept of "uploading files" (Round 1) to the specific mechanics of keeping multiple devices in sync efficiently. This involves detailing how files are broken down, how changes are detected, how users are notified, and how conflicts are managed.

**Architectural Drivers to Address**

* **US-2.1**: Cross-Device Synchronization
* **US-2.2**: Conflict Resolution
* **PF-001**: Delta Sync Efficiency
* **PF-003**: Real-Time Synchronization
* **AV-004**: Network Connection Drops (Resumable Uploads)
* **C-1**: File Size Limit
* **C-10**: Sync Logic
* **C-11**: Notification

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

**Modules**

- **Client Module**: This needs detailed decomposition to handle file watching, chunking, hashing, and local state management.
- **Block Service Module**: Needs to be refined to handle individual block operations (check existence, upload, retrieve) rather than just "file" operations.
- **API Service Module**: Needs to handle the "commit" phase of a synchronization, ensuring atomic updates to file metadata and detecting conflicts.
- **Notification Service**: A new internal element is required to manage the connection state with online clients and trigger updates.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
---------------------

* **De-duplication & Delta Sync (PF-001)**: Using **Fixed-Size Chunking** to break files into blocks allows identifying changed parts by hashing.
* **Optimistic Concurrency Control (US-2.2)**: Using versions in the Metadata DB to detect conflicts rather than locking files (pessimistic locking).
* **Resumable Uploads (AV-004)**: Treating file uploads as a collection of independent block uploads allows retries on specific failed blocks without restarting the whole file.

**Architectural patterns**
----------------------

* **Long Polling (Async Client-Server Communication)**: Maintaining open HTTP connections to push updates (File UUID X changed) to clients without the complexity of WebSockets.

**Reference architectures**
-----------------------

* **Cloud-Native Storage Architecture**: Leveraging managed Object Storage (S3) for blobs, Relational DB (RDS) for metadata, and Amazon ElastiCache (Redis) for decoupled messaging between services.

Given the selection between the following alternatives:

**Alternative 1: Chunking Strategy - Fixed-Size vs Rolling Hash**

* **Design Choice**: **Fixed-Size Chunking**
* **Analysis**:
  * **Strengths**: Simpler implementation; aligns better with S3 multipart upload boundaries; lower CPU overhead than rolling checksums.
  * **Weaknesses**: If a byte is inserted at the beginning of a file, all subsequent block boundaries shift, leading to 0% deduplication for that update.
  * **Rationale**: For a general-purpose drive (documents, media), "append" operations or full rewrites are clearer. Rolling hash (like rsync) is superior for edits but significantly more complex to implement and tax on the client CPU (hashing sliding windows).

**Alternative 2: Real-time Notifications - Long Polling vs WebSockets**

* **Design Choice**: **Long Polling**
* **Analysis**:
  * **Strengths**: Uses standard HTTP; stateless (mostly) servers; works easily with standard Load Balancers.
  * **Weaknesses**: Slightly higher latency than WebSockets; header overhead.
  * **Rationale**: Recommended by constraints (C-11). File updates are not "chatty" (like a messaging app). A user might go hours without an update. Keeping millions of WebSocket connections open is resource-intensive for the LB. Long polling is a "Good Enough" compromise.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

**1. Client Module Refinement:**

* **File Watcher**: Monitors local file system for changes.
* **Chunker**: Splits files into blocks.
* **Hasher**: Calculates SHA-256 for blocks.
* **Sync Manager**: Orchestrates the sync process.
  * *Logic*:
    1. Detect change.
    2. Chunk & Hash.
    3. Request "Commit metadata" to API with list of hashes.
    4. API responds with "Need these blocks".
    5. Sync Manager uploads missing blocks to Block Service.
    6. Sync Manager finalizes commit with API.

**2. Block Service Module Refinement:**

* **Block Store Interface**: Abstract S3 interactions.
* **Block API**: `PUT /blocks/{hash}`, `GET /blocks/{hash}`.
* *Responsibility*: Store raw encrypted bytes addressed by hash. Independent of *which* file owns the block.

**3. API Service Module Refinement:**

* **Metadata Manager**:
  * `initiateUpload(fileName, list_of_block_hashes)` -> returns `uploadID` and `missing_blocks`.
  * `completeUpload(uploadID)` -> verifies all blocks exist, increments file version, updates metadata.

**4. Notification Service & Message Queue Refinement:**

* **Message Queue (ElastiCache/Redis)**: Acts as the Pub/Sub bus. API services publish "FileUpdated" events here.
* **Notification Queue Worker**: Consumes events from Redis and routes them to the specific long-polling connection for the user.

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

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

### Analysis of the Design against Drivers

* **PF-001 (Delta Sync)**: Addressed by chunking. Only changed blocks are uploaded.
* **C-1 (Large Files)**: Addressed by chunking. 10GB file = ~2500 blocks of 4MB. Manageable.
* **US-2.1 (Sync)**: Addressed by the sync protocol and notification updates.
* **US-2.2 (Conflict)**: Addressed by Version check at API level.
* **C-11 (Notification)**:The Notification Service provides the trigger. By decoupling it from the API server, we keep the main request path stateless. Long polling ensures timely updates without polling overhead.
