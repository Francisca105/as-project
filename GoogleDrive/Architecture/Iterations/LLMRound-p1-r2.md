# Round 2: Core Mechanics - Synchronization and Performance

## Step 1: Review Inputs

**Purpose of the design round**: Design the detailed mechanisms for efficient file synchronization, consistency, and performance optimization (Delta Sync, Block-level deduplication).

**The primary functional requirements**:
- **US-2.1: Cross-Device Synchronization** (P1): Changes on one device propagate to others automatically using delta sync.
- **US-2.2: Conflict Resolution** (P1): Users are informed of concurrent mods and can resolve conflicts.

**The primary quality attribute (QA) scenarios**:
- **PF-001: Delta Sync Efficiency** (P1): Upload only modified blocks for large files.
- **PF-003: Real-Time Synchronization** (P2): Notifications of changes within seconds.
- **AV-004: Network Connection Drops** (P2): Support resumable uploads.

**Any constraints**:
- **C-1: File Size Limit**: 10GB limit, requires efficient handling (chunking) and resumable support.
- **C-5: Consistency Model**: Strong consistency required.
- **C-10: Sync Logic**: Delta sync and resumable uploads required.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: Define the synchronization protocol, data chunking strategy, and conflict resolution mechanism to ensure efficient, reliable, and consistent file storage and retrieval.

**Architectural Drivers to Address**: US-2.1, US-2.2, PF-001, PF-003, C-1, C-10.

## Step 3: Choose One or More Elements of the System to Refine

**Modules**
- **Client Module**: Needs detailed decomposition to handle file watching, chunking, hashing, and local state management.
- **Block Service Module**: Needs to handle block upload/retrieval and potentially deduplication checks.
- **APIServiceModule**: Needs to handle file metadata versions and block lists.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

**Design Concepts**:

1.  **Block-Level Chunking & Hashing (Delta Sync)**:
    *   *Concept*: Split files into smaller blocks (e.g., 4MB). Identify blocks by their hash (e.g., SHA-256).
    *   *Rationale*: satisfies **PF-001 (Delta Sync)** and **C-1 (File Size/Resumable)**. When a file changes, only blocks with new hashes need to be uploaded. If upload drops, we only retry missing blocks.
    *   *Alternative*: RSYNC algorithm (rolling hash). *Decision*: Fixed-size chunking is simpler to implement and sufficient for most "Drive" use cases, though rolling hash is better for insertions. We'll assume a chunking strategy that balances complexity and efficiency.

2.  **Optimistic Concurrency Control (Versioning)**:
    *   *Concept*: Each file has a version number in the metadata database. Updates must match the `base_version`. If the DB version > `base_version`, the update is rejected (Conflict).
    *   *Rationale*: satisfies **US-2.2 (Conflict Resolution)** and **C-5 (Strong Consistency)**.

3.  **Metadata Separation (File vs. Blocks)**:
    *   *Concept*: The "File" entity in DB stores metadata (name, parent, permissions, version). A separate relationship stores the ordered list of Block Hashes that make up the file version.
    *   *Rationale*: Enables deduplication (same block hash used by multiple files/versions) and efficient updates.

4.  **Notification Service (Push)**:
    *   *Concept*: Use long-polling or a dedicated Push Notification Service to inform clients of changes.
    *   *Rationale*: Satisfies **PF-003 (Real-Time Sync)**.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

**1. Client Module Refinement:**
*   **File Watcher**: Monitors local file system for changes.
*   **Chunker**: Splits files into blocks.
*   **Hasher**: Calculates SHA-256 for blocks.
*   **Sync Manager**: Orchestrates the sync process.
    *   *Logic*:
        1.  Detect change.
        2.  Chunk & Hash.
        3.  Request "Commit metadata" to API with list of hashes.
        4.  API responds with "Need these blocks".
        5.  Sync Manager uploads missing blocks to Block Service.
        6.  Sync Manager finalizes commit with API.

**2. Block Service Module Refinement:**
*   **Block Store Interface**: Abstract S3 interactions.
*   **Block API**: `PUT /blocks/{hash}`, `GET /blocks/{hash}`.
*   *Responsibility*: Store raw encrypted bytes addressed by hash. Independent of *which* file owns the block.

**3. API Service Module Refinement:**
*   **Metadata Manager**:
    *   `initiateUpload(fileName, list_of_block_hashes)` -> returns `uploadID` and `missing_blocks`.
    *   `completeUpload(uploadID)` -> verifies all blocks exist, increments file version, updates metadata.

## Step 6: Sketch Views and Record Design Decisions

**Module View (Decomposition)**:
*   Update `Client Module` to show `Watcher`, `Chunker`, `SyncEngine`, `LocalDB`.
*   Update `Block Service` to show `BlockController` and `S3Connector`.

**Sequence Diagram (Delta Sync)**:
*   Show interaction: Client -> API (Check Blocks) -> API (Return missing) -> Client -> Block Svc (Upload Blocks) -> Client -> API (Commit).

**Sequence Diagram (Conflict)**:
*   Show: Client A reads V1. Client B reads V1. Client A writes V2 (Success). Client B writes V2 (Fail: Conflict).

**Data Model Decision**:
*   **Table**: `Files` (ID, Name, Version, ...)
*   **Table**: `Block` (Hash, S3Location, Size)
*   **Table**: `File_Version_Blocks` (FileID, Version, BlockHash, OrderIndex)

## Step 7: Analyze the Design

*   **PF-001 (Delta Sync)**: Addressed by chunking. Only changed blocks are uploaded.
*   **C-1 (Large Files)**: Addressed by chunking. 10GB file = ~2500 blocks of 4MB. Manageable.
*   **US-2.1 (Sync)**: Addressed by the sync protocol and notification updates.
*   **US-2.2 (Conflict)**: Addressed by Version check at API level.
