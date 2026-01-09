# Round 3: Security, Collaboration, and Data Lifecycle

## Step 1: Review Inputs

### Design Purpose

The purpose of this round is to layer in the critical cross-cutting concerns of **Security** (Encryption), **Collaboration** (Sharing), and **Data Lifecycle** (Archiving). Now that the core data flow (Round 1) and synchronization mechanics (Round 2) are defined, we must ensure the data is secure at rest, can be safely shared between users, and that storage costs are managed via cold storage policies.

**Primary Functional Requirements (User Stories)**

* **US-4.1: Share Files (P1)** - Users can share files with specific users (Read/Write permissions).
* **US-5.1: Data Encryption (P1)** - "Files in the storage must be encrypted" (from Case Study).
* **US-1.3: Organize Files (P2)** - Indirectly related to metadata structure for sharing.

**Primary Quality Attribute Scenarios**

* **SE-001: Data Confidentiality (P1)** - Data at rest must be unreadable if physical storage is compromised.
* **SE-002: Secure Transmission (P1)** - All data in transit must be encrypted (HTTPS/TLS).
* **SE-003: Access Control (P1)** - Users can only access files they own or are shared with them.
* **SE-004: Access Revocation (P1)** - Revoked access stops recipient from viewing/downloading immediately.
* **SC-002: Storage Capacity Expansion (Cost Efficiency) (P2)**: Inactive data should move to cheaper storage (Glacier) automatically.

**Constraints**

* **C-2: Communication Standards** (P1) - All file data must be encrypted in transit and at rest.
* **C-3: Storage Infrastructure** – Active blocks in S3; cold data in Glacier.
* **C-6: Security** - All APIs require user authentication; HTTPS mandatory.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: Refine the architecture to incorporate comprehensive security mechanisms (encryption at rest and in transit), implement granular access control for file sharing, and establish a data lifecycle management strategy to optimize storage costs.

**Architectural Drivers to Address**:

* **US-1.3**: Organize Files
* **US-4.1**: Share Files
* **US-5.1**: Data Encryption
* **SE-001**: Data Encryption at Rest
* **SE-002**: Secure Transmission
* **SE-003**: Access Control
* **SE-004**: Access Revocation
* **SC-002**: Storage Capacity Expansion
* **C-2**: Encryption Standards
* **C-3**: Cold Storage
* **C-6**: Security Protocols

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

**Modules**

* **Block Service Module**: Needs to be refined to conduct **Server-Side Encryption**. It handles the raw data bytes and must ensure they are encrypted before writing to persistent storage.
* **API Service Module**: Needs to include **Authorization Logic** (checking ACLs on every request) and **Sharing Logic** (endpoints to grant/revoke permissions).
* **Data Access Module (Metadata DB)**: The database schema needs to be extended to support **Access Control Lists (ACLs)**, roles, and shared file visibility.

**Components-and-Connectors**

* **Key Management Service (KMS) (New Element)**: A new external or cloud-managed component essential for **SE-001 (Confidentiality)**. It generates and manages the Master Keys used to encrypt Data Keys.
* **S3 Bucket Configuration**: Needs to be updated with **Lifecycle Policies** to handle the transition to Cold Storage.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural tactics**
---------------------

* **Envelope Encryption (Security)**: Protects data at rest (SE-001) by encrypting the data with a unique Data Encryption Key, which is then encrypted by a master key in a KMS. This limits the blast radius of a compromised key and facilitates key rotation.
* **Automated Tiering/Lifecycle Management (Cost)**: Leveraging S3 Lifecycle policies to automatically transition inactive objects to Glacier (SC-002), offloading the complexity of "Garbage Collection" code.

**Architectural patterns**
----------------------

* **Resource-Based Access Control Lists (ACLs)**: Storing explicit permissions (Owner, Editor, Viewer) for each resource (file/folder) to enable granular, user-to-user sharing (US-4.1), which allows defining specific access rights per file.

**Reference architectures**
-----------------------

* **Cloud-Native Security Architecture**: Integrating managed identity (IAM) and Key Management Services (KMS) rather than building custom crypto-services.

Given the selection between the following alternatives for Data Confidentiality (SE-001):

* **Alternative 1: Envelope Encryption (Server-Side with KMS)**

  * **Strengths**: Simpler for users (no key management); Easy sharing (system handles key exchange); Supports key rotation via KMS.
  * **Weaknesses**: Requires trust in the service provider; KMS adds a network round-trip.
  * **Decision**: **Selected**. Fits the "User Experience" priority while providing strong security compliance.
* **Alternative 2: Client-Side Encryption (Zero Knowledge)**

  * **Strengths**: Provider cannot access data (highest confidentiality).
  * **Weaknesses**: If user loses key, data is lost; Sharing is complex (need to securely exchange keys between clients); Deduplication is impossible across users.
  * **Rationale**: Rejected because it complicates the primary user stories (Sharing, Recovery) too much for a general-purpose Drive product.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we will apply the design concepts identified in Step 4 the software elements to refine chosen in Step 3 in order to create structures (module, component-and-connector, allocation):

**1. Key Management Service (KMS)**

* **Instantiating elements**:
  * A managed service instance (e.g., AWS KMS) configured with Customer Master Keys (CMKs).
* **Associating responsibilities and identifying properties**:
  * Responsibility: Generate cryptographically secure random keys.
  * Responsibility: Encrypt and Decrypt Data Encryption Keys (DEKs) using the Master Key.
  * Responsibility: Manage Master Key lifecycle (rotation, disablement).
* **Designing interfaces**:
  * `GenerateDataKey(KeyID)` -> Returns `{PlaintextKey, CiphertextKey}`
  * `Decrypt(CiphertextKey)` -> Returns `{PlaintextKey}`

**2. Block Service (Encryption Handler)**

* **Instantiating elements**:
  * New submodule `EncryptionHandler` within the Block Service.
* **Associating responsibilities and identifying properties**:
  * Responsibility: Perform AES-256 encryption on incoming block data streams using the Plaintext DEK.
  * Responsibility: Call KMS `GenerateDataKey` for new uploads.
  * Responsibility: Call KMS `Decrypt` for downloads.
  * Responsibility: Store the `{block_hash, encrypted_content, encrypted_dek}` tuple in the storage backend (S3 metadata).
* **Establish relationships between elements**:
  * Depends on `KMS` for key operations.
  * Depends on `StorageConnector` (S3) to persist encrypted data.
* **Designing interfaces**:
  * `POST /blocks`: Input: `Raw Bytes`.
    * Logic: Hash -> KMS Generate DEK -> Encrypt Block -> Store Block + EncDEK -> Return Hash.

**3. API Service (Access Control Manager)**

* **Instantiating elements**:
  * New submodule `AccessControlManager`.
  * New submodule `SharingService`.
* **Associating responsibilities and identifying properties**:
  * Responsibility: Enforce Authorization before any file/folder metadata operation by checking the `permissions` table.
  * Responsibility: Manage Sharing operations (adding/removing `permissions` entries).
* **Establish relationships between elements**:
  * Interacts with `MetadataDAO` to read/write permissions.
  * Invoked by `MetadataManager` for every protected operation.
* **Designing interfaces**:
  * `POST /files/{id}/share`: `{ target_email: string, role: 'viewer'|'editor' }`
  * `POST /files/{id}/revoke`: `{ target_user_id: string }`
  * `internal checkPermission(userID, fileID, operation)`: Returns boolean.

**4. Metadata Database (Schema Update)**

* **Instantiating elements**:
  * New Table `permissions`.
  * Updated Table `files`.
* **Associating responsibilities and identifying properties**:
  * `permissions` Table: Stores the many-to-many relationship betweens Users, Files, and Roles.
    * Columns: `file_id` (FK), `user_id` (FK), `role` (Enum).
  * `files` Table Update: Supports lifecycle management.
    * Columns: Add `storage_class` ('STANDARD', 'GLACIER') and `is_archived` (boolean).
* **Establish relationships between elements**:
  * Accessed by `AccessControlManager` (API Service) for permission validation queries.
  * Accessed by `SharingService` (API Service) for granting/revoking access.
  * Referenced by `Users` and `Files` tables via Foreign Keys constraints to ensure referential integrity.
* **Designing interfaces**:
  * `CREATE TABLE permissions (file_id UUID REFERENCES files, user_id UUID REFERENCES users, role VARCHAR, PRIMARY KEY (file_id, user_id));`
  * `ALTER TABLE files ADD COLUMN storage_class VARCHAR DEFAULT 'STANDARD';`
  * `ALTER TABLE files ADD COLUMN is_archived BOOLEAN DEFAULT FALSE;`

## Step 6: Sketch Views and Record Design Decisions

### Module View (Security & Sharing Updates)

* **API Service**: Added `Access Control Manager` and `Sharing Service`.
```mermaid
  sequenceDiagram
  participant B as Block Service
  participant KMS as KMS
  participant S3 as S3 Bucket

  C->>B: PUT /blocks (RawBytes)
  Note over B: Calculate Hash (H)
  B->>KMS: GenerateDataKey(MasterKeyID)
  KMS-->>B: Returns {DEK, EncryptedDEK}
  B->>B: Encrypt(RawBytes, DEK) -> EncData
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

| Driver              | Decision                               | Rationale                                                                    | Alternatives and trade-off                                                                                                       |
| ------------------- | -------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| SE-001 (Encryption) | **Envelope Encryption** with KMS | Protects data at rest with unique keys w/o scaling issues of key management. | **Client-Side Encryption**: Higher security but harder for users (lost keys = lost data). **Single Key**: Too risky. |
| US-4.1 (Sharing)    | **Resource-Based ACLs** in DB    | Allows granular P2P sharing not possible with simple Role-Based access.      | **Unix-style permissions**: Too simple. **RBAC**: Too broad. Trade-off: ACL lookups add DB load.                     |
| SC-002 (Archival)   | **S3 Lifecycle Policies**        | "Serverless" solution. Highly reliable and zero maintenance code.            | **Custom Archiver Service**: Expensive to build and maintain state.                                                        |

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

* **US-4.1 (Sharing)**: Fully addressed. The new `Permissions` table and `SharingService` allow users to grant specific roles (Viewer/Editor) to other users, enabling granular collaboration.
* **US-5.1 (Data Encryption)**: Fully addressed. The `EncryptionHandler` ensures files are encrypted before storage and decrypted on download, meeting the functional requirement.
* **US-1.3 (Organize Files)**: Addressed. The metadata schema updates (`parent_id`) support folder hierarchies, facilitating the organization of shared and private content.
* **SE-001 (Data Confidentiality)**: Fully addressed. Data is encrypted at rest using Envelope Encryption. Even if physical storage (S3) is compromised, the data remains unreadable without the keys from KMS.
* **SE-002 (Secure Transmission)**: Addressed. The architecture reaffirms the use of HTTPS/TLS for all interactions (Client-LB, LB-API, LB-Block), ensuring data in transit is secure.
* **SE-003 (Access Control)**: Fully addressed. The `AccessControlManager` enforces checks against the `permissions` table for every relevant API call, ensuring users only access authorized resources.
* **SE-004 (Access Revocation)**: Addressed. The `revoke` interface in the API Service facilitates immediate removal of permissions, triggering cache invalidation to stop access instantly.
* **SC-002 (Storage Capacity/Archival)**: Addressed via configuration. S3 Lifecycle Policies automatically transition inactive data to Glacier, and the `storage_class` metadata flag allows the application to handle restoration delays gracefully.
* **C-2 (Encryption Standards)**: Met. The design specifies the use of AES-256 via the AWS KMS integration.
* **C-3 (Cold Storage)**: Met. The architecture explicitly leverages a Cold Storage Provider (Glacier) for inactive data.
* **C-6 (Security Protocols)**: Met. Authentication is a prerequisite for the new `AccessControlManager`, fulfilling the security protocol constraint.
