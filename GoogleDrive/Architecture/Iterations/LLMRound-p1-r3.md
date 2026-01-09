# Round 3: Security, Collaboration, and Data Lifecycle

## Step 1: Review Inputs

### Design Purpose
The purpose of this round is to layer in the critical cross-cutting concerns of **Security** (Encryption), **Collaboration** (Sharing), and **Data Lifecycle** (Archiving). Now that the core data flow (Round 1) and synchronization mechanics (Round 2) are defined, we must ensure the data is secure at rest, can be safely shared between users, and that storage costs are managed via cold storage policies.

### Primary Functional Requirements (User Stories)
*   **US-4.1: Share Files (P1)**: Users can share files with specific users (Read/Write permissions).
*   **US-5.1: Data Encryption (P1)**: "Files in the storage must be encrypted" (from Case Study).
*   **US-1.3: Organize Files (P2)**: Indirectly related to metadata structure for sharing.

### Primary Quality Attribute Scenarios
*   **SE-001: Data Confidentiality (P1)**: Data at rest must be unreadable if physical storage is compromised.
*   **SE-002: Secure Transmission (P1)**: All data in transit must be encrypted (HTTPS/TLS).
*   **SE-003: Access Control (P1)**: Users can only access files they own or are shared with them.
*   **SC-002: Storage Capacity Expansion (Cost Efficiency) (P2)**: Inactive data should move to cheaper storage (Glacier) automatically.

### Constraints
*   **C-3: Encryption**: Files must be encrypted at rest.
*   **C-12: Sharing Model**: Implicit requirement to support permissions (Owner, Editor, Viewer).
*   **C-13: Cold Storage**: Use of Amazon S3 Glacier for inactive data.

## Step 2: Establish Iteration Goal by Selecting Drivers

### Iteration Goal
**Iteration Goal**: Refine the **Metadata Data Model** and **Block Service** to support:
1.  **Server-Side Encryption**: To secure data at rest without complex client-side key management for now (per case study simplicity).
2.  **Access Control Lists (ACLs)**: To manage shared access to files.
3.  **Archival Policy**: A mechanism to identify and move cold data.

### Architectural Drivers to Address
*   **US-4.1 (Share)**
*   **US-5.1 (Encryption)**
*   **SE-001 (Confidentiality)**
*   **SE-003 (Access Control)**
*   **SC-002 (Archival)**

## Step 3: Choose One or More Elements of the System to Refine

To satisfy the drivers selected for this iteration, we need to refine the following elements:

1.  **Metadata Database**:
    *   Needs schema updates to store **Permissions/ACLs** (Who can access what?).
    *   Needs to track encryption metadata (Key References).
    *   Needs to track "Last Access Time" or "Archival Status" for lifecycle management.

2.  **API Service (Logic Layer)**:
    *   Must implement the **Authorization Logic** (checking ACLs on every request).
    *   Must handle new API endpoints for sharing (`grantPermission`, `revokePermission`).

3.  **Block Service**:
    *   Responsible for **Server-Side Encryption** (as per Case Study: "Block servers ... encrypt them").
    *   Must interact with a Key Management Service to secure the encryption keys.

4.  **Key Management Service (KMS) (New Element)**:
    *   Essential for SE-001 (Confidentiality). We need a centralized place to manage Master Keys used to encrypt the Data Keys.

5.  **Archival Worker (New Element)**:
    *   A background process (or S3 configuration) to handle the migration of data to Cold Storage.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

### 1. Security: Envelope Encryption (US-5.1, SE-001)
*   **Concept**: Use **Envelope Encryption**.
    *   Each Block (or File) is encrypted with a unique **Data Encryption Key (DEK)**.
    *   The DEK is encrypted using a **Master Key (MK)** stored in a dedicated KMS (e.g., AWS KMS).
    *   The Block Store saves `{EncryptedData, EncryptedDEK}`.
*   **Rationale**: Protecting billions of files with a single key is risky. Encrypting every file with a unique key is secure, but storing those keys is hard. Envelope encryption solves this by protecting the many keys with one master key, allowing for easier key rotation and management without re-encrypting the actual data chunks (User Stories match the Case Study description for block-level encryption).

### 2. Collaboration: Access Control Lists (ACLs) (US-4.1, SE-003)
*   **Concept**: **Resource-Based ACLs** stored in the Metadata DB.
*   **Details**: Create a `Permissions` table linking `FileID`, `UserID`, and `Role` (Owner, Editor, Viewer).
*   **Rationale**: "Drive" folders often have complex, granular permissions (nested folder inheritance). Storing explicit ACLs provides the flexibility required compared to simple RBAC.

### 3. Data Lifecycle: Automated Tiering Policies (SC-002)
*   **Concept**: **Storage Lifecycle Policies** (Infrastructure-as-Code driven).
*   **Details**: Instead of writing complex application logic to move blocks, we will leverage the Cloud Storage Provider's native lifecycle features (e.g., Amazon S3 Lifecycle Rules).
    *   *Rule*: "Move objects tagged 'inactive' or older than X days to Glacier".
    *   *Application Logic*: The Metadata DB tracks `last_accessed`. A background job updates the storage tier status in the DB so the UI knows if a file needs "retrieving" (async restore) or is immediately available.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### 1. API Service (Metadata Manager) Refinement
*   **Responsibilities**:
    *   Enforce **Authorization** before any metadata operation.
    *   Manage **Sharing** (add/remove entries in ACL table).
*   **Updated Interfaces**:
    *   `POST /files/{id}/share`: `{ target_email: string, role: 'viewer'|'editor' }`
        *   *Validation*: Caller must be 'Owner' or 'Editor'.
    *   `internal checkPermission(userID, fileID, operation)`: Returns boolean. Checks `Permissions` table.

### 2. Block Service (Encryption Handler) Refinement
*   **Responsibilities**:
    *   Perform **AES-256** encryption on incoming blocks.
    *   Generate DEK for new blocks.
    *   Contact KMS to encrypt DEK.
    *   Store `{block_hash, encrypted_content, encrypted_dek}`.
*   **Updated Interfaces**:
    *   `POST /blocks`: Input: `Raw Bytes`.
        *   Logic:
            1.  Calculate Hash (H).
            2.  Generate DEK.
            3.  Encrypt Data -> `EncData`.
            4.  `KMS.encrypt(DEK)` -> `EncDEK`.
            5.  Store `EncData` + `EncDEK` in S3 (Object Metadata).
            6.  Return `H`.

### 3. Metadata Database (Schema Update)
*   **New Table: `permissions`**
    *   `file_id` (FK to Files)
    *   `user_id` (FK to Users)
    *   `role` (Enum: OWNER, EDITOR, VIEWER)
*   **Updated Table: `files`**
    *   Add `is_archived` (boolean) - To handle UI state for cold files.
    *   Add `storage_class` (string) - 'STANDARD', 'GLACIER'.

### 4. Key Management Service (KMS)
*   **Responsibilities**:
    *   Manage Master Customer Keys (CMK).
    *   Provide `Encrypt(KeyID, Plaintext)` and `Decrypt(KeyID, Ciphertext)` APIs.

### 5. Archival Process (Lifecycle)
*   **Implementation**: **S3 Lifecycle Rules**.
    *   Rule: "Objects in bucket `drive-blocks` not accessed for 90 days -> Move to Glacier".
    *   **Async Job**: `InventoryScanner`.
        *   Runs daily.
        *   Checks S3 Inventory reports.
        *   If object class changes to Glacier, updates `blocks` metadata in DB so clients know retrieval will be slow (Async restore flow).

## Step 6: Sketch Views and Record Design Decisions

### Module View (Security & Sharing Updates)
*   **API Service**: Added `ACL Manager` sub-module.
*   **Block Service**: Added `Encryption Handler` and `KMS Connector`.
*   **External**: Added `Key Management Service (KMS)`.

### Sequence Diagram: Secure Block Upload (Envelope Encryption)
```mermaid
sequenceDiagram
    participant C as Client
    participant B as Block Service
    participant KMS as KMS
    participant S3 as S3 Bucket

    C->>B: PUT /blocks (RawBytes)
    Note over B: Calculate Hash (H)
    B->>B: Generate Data Key (DEK)
    B->>B: Encrypt(RawBytes, DEK) -> EncData
    B->>KMS: Encrypt(DEK, GlobalMasterKey)
    KMS-->>B: Returns EncryptedDEK
    B->>S3: PutObject(Key=H, Body=EncData, Meta={Key: EncryptedDEK})
    S3-->>B: Success
    B-->>C: 200 OK (Hash H)
```

### Sequence Diagram: Sharing a File
```mermaid
sequenceDiagram
    participant Owner
    participant API as API Service
    participant DB as Metadata DB
    participant Push as Notification Svc
    participant Target as Recipient

    Owner->>API: POST /files/{id}/share (TargetEmail, Role=Editor)
    API->>DB: Verify Owner's Permission
    API->>DB: Lookup UserID for TargetEmail
    API->>DB: INSERT INTO permissions (FileID, TargetID, Role)
    API->>Push: Send Notification(TargetID, "File Shared")
    Push-->>Target: "Owner shared 'Doc.txt' with you"
    API-->>Owner: 200 OK
```

### Design Decisions Record

1.  **Envelope Encryption**: chosen for **SE-001**.
    *   *Decision*: Encrypt data with unique persistent keys (DEK), and encrypt those keys with a Master Key.
    *   *Trade-off*: Adds latency to upload/download (KMS RTT), but simplifies key rotation and massive scale key management.
2.  **Resource-Based ACLs**: chosen for **US-4.1**.
    *   *Decision*: Store explicit permissions in a dedicated table rather than checking directory bits.
    *   *Reasoning*: Allows sharing a file deep in a hierarchy without sharing the parent folders.
3.  **S3 Lifecycle Policies**: chosen for **SC-002**.
    *   *Decision*: Offload archival logic to S3.
    *   *Benefit*: Reduces code complexity. No "Cron job" needed to move bytes, only to update metadata status.

## Step 7: Analyze the Design

*   **SE-001 (Confidentiality)**: Addressed. Even if S3 is leaked, data is encrypted. If DB is leaked, data is still encrypted (keys are in KMS/S3 headers).
*   **US-4.1 (Sharing)**: Addressed by ACLs.
*   **SC-002 (Archival)**: Addressed by Lifecycle policies.
*   **Performance Impact**: Encryption adds CPU overhead and a KMS network call per block. This is acceptable for P1 security requirements but might require caching the specific DEK if we grouped blocks (Trade-off: Deduplication fails if blocks have different keys? *Refinement needed: Block deduplication relies on Hash of PLAINTEXT. If we encrypt unique DEK per block, we can't dedup at storage level easily? Correction: We encrypt the block. If two files have same block, they have same hash. If we re-encrypt same block with new Key, it's different data. To maintain Deduplication with Encryption: The System must use Convergent Encryption (Key = Hash of Content) OR use a global key for deduplication. Given "Case Study" usually implies simple deduplication priority, we might accept that identical blocks uploaded by different users are stored twice if they have different keys (Security > Storage Efficiency here).*
    *   *Decision Refinement*: For this round, we accept that standard Envelope Encryption might reduce deduplication efficiency across users (User A's block is encrypted with Key A, User B's with Key B). Deduplication *within* a user's account or file version history is maintained if the same DEK is reused or if the client deduplicates before send. **Final Call**: We prioritize **SE-001**. Blocks are encrypted. Deduplication is best-effort or requires identical keys (Convergent). We will assume standard Envelope Encryption for maximum security.
