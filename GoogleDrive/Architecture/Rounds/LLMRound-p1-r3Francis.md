# Round 3

## Step 1: Review Inputs

**Purpose of the design round**: The primary purpose of this round is to address the security concerns (encryption and access control), enable collaboration features (file sharing), and manage the data lifecycle (archiving inactive data) as outlined in the Design Plan (Round 3).

**The primary functional requirements**:
*   **US-4.1: Share Files** (P1): Users can grant access rights to specific other users.
*   **US-5.1: Data Encryption** (P1): Files are encrypted before being stored and decrypted upon download.

**The primary quality attribute (QA) scenarios**:
*   **SE-001: Data Encryption at Rest** (P1): 0% leakage if physical storage is compromised.
*   **SE-002: Secure Transmission** (P1): All traffic encrypted via HTTPS/SSL.
*   **SE-003: Access Control** (P1): Users can only access files they are authorized for.
*   **SE-004: Access Revocation** (P1): Revoked access stops recipient from viewing/downloading immediately.
*   **SC-002: Storage Capacity Expansion** (P1): Auto-move inactive data to cold storage when approaching capacity (or based on policy).

**Any constraints**:
*   **C-2: Communication Standards** (P1): All file data must be encrypted in transit and at rest.
*   **C-3: Storage Infrastructure** (P1): Inactive data must be moved to cold storage (e.g., Amazon S3 Glacier).
*   **C-6: Security** (P1): All APIs require user authentication; HTTPS mandatory.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: Refine the architecture to incorporate comprehensive security mechanisms (encryption at rest and in transit), implement granular access control for file sharing, and establish a data lifecycle management strategy to optimize storage costs.

**Architectural Drivers to Address**:
*   **US-4.1**: Share Files
*   **US-5.1**: Data Encryption
*   **SE-001**: Data Encryption at Rest
*   **SE-002**: Secure Transmission
*   **SE-003**: Access Control
*   **SE-004**: Access Revocation
*   **SC-002**: Storage Capacity Expansion
*   **C-2**: Encryption Standards
*   **C-3**: Cold Storage
*   **C-6**: Security Protocols

## Step 3: Choose One or More Elements of the System to Refine

To implement the security, collaboration, and data lifecycle requirements, we must refine the following elements identified in previous rounds:

**Modules**
*   **Block Service Module**: This module handles the raw data bytes. We need to refine it to ensure that all data is encrypted before being written to storage (Encryption at Rest service) and to potentially handle or coordinate the transition of objects to Cold Storage (Lifecycle).
*   **API Service Module**: This module processes all control-plane operations. It must be refined to include robust **Authorization Logic** (checking permissions on every request) and **Sharing Logic** (managing the addition/removal of permissions).
*   **Data Access Module (Metadata DB)**: The database schema needs to be extended to support Access Control Lists (ACLs), roles, and shared file visibility.

**Components-and-Connectors**
*   **Block Server Cluster**: Needs to be augmented with encryption/decryption capabilities.
*   **API Server Cluster**: Needs to integrate with an Authorization component.
*   **New Component: Archiver/Lifecycle Manager**: We likely need a background process or service to manage the policy-based movement of data from S3 Standard to Glacier (C-3, SC-002). This might be a cloud-native configuration (S3 Lifecycle Policies) or a dedicated component.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural Tactics**
*   **Security (Confidentiality)**: 
    *   *Encrypt Data*: Apply encryption to file blocks before writing them to the persistent store (S3).
    *   *Manage Keys*: Use a dedicated mechanism to generate, store, and rotate encryption keys, separate from the data.
*   **Security (Authorization)**:
    *   *Authorize Actors*: Check permissions for every request against an Access Control List (ACL).
    *   *Limit Access*: Default to "Deny All" unless explicitly granted.
*   **Performance/Scalability (Resource Management)**:
    *   *Schedule Resources*: Use automated policies to move data to cheaper storage tiers based on age or access frequency.

**Architectural Patterns**
*   **Envelope Encryption**: To manage the scale of billions of files, we cannot use a single key for everything (security risk) nor store keys with files (security risk). We will use *Envelope Encryption*:
    1.  A central Master Key (MK) is kept in a secure **Key Management Service (KMS)**.
    2.  For each file (or block), a unique Data Key (DK) is generated.
    3.  The data is encrypted with the DK.
    4.  The DK is encrypted with the MK.
    5.  The Encrypted Data and the Encrypted DK are stored.
*   **Access Control List (ACL)**: A flexible model where each file or folder has a list of specific users and their permissions (Read, Write, Admin). This supports the "Share with User X" requirement better than simple Role-Based Access Control (RBAC).

**Reference Architectures**
*   **Cloud Native Storage Lifecycle**: Instead of building a custom "Archiver" service that scans DBs and moves files (complex, stateful), we will leverage the *Cloud Storage Provider's Lifecycle Policies* (e.g., S3 Lifecycle rules) to automatically transition objects to Glacier after N days.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

1.  **Key Management Service (KMS)**:
    *   **Responsibilities**: Generate safe random keys; Encrypt and Decrypt Data Keys using Master Keys; Manage Master Key rotation.
    *   **Relationships**: Called by the **Block Service** during upload/download.
    *   **Interface**: `GenerateDataKey()`, `DecryptDataKey()`.

2.  **Encryption Module (in Block Service)**:
    *   **Responsibilities**: Request keys from KMS; Perform AES-256 encryption on file blocks; Handle valid padding and initialization vectors (IVs).
    *   **Relationships**: Interacts with KMS and S3.

3.  **Access Control Manager (in API Service)**:
    *   **Responsibilities**: Validate if the authenticated user has the required permission (Read/Write) for the target resource ID. Enforce ACLs stored in the Metadata DB.
    *   **Relationships**: Called by all API endpoints before processing business logic.

4.  **ACL Schema (in Metadata DB)**:
    *   **Responsibilities**: Persist the M:N relationship between Files/Folders and Users, including permission levels.

## Step 6: Sketch Views and Record Design Decisions

### Module View (Refined)
*   **BlockServiceModule**: Now contains `EncryptionService`.
*   **APIServiceModule**: Now contains `AccessControlManager` and `SharingService`.

### Component-and-Connector View (Refined)
*   **KMS (External/Managed)**: A new component connected to the **Block Server Cluster**.
*   **S3**: Now configured with **Lifecycle Policies**.

### Design Decisions

**Decision 3.1: Envelope Encryption with KMS**
*   **Driver**: SE-001 (Encryption at Rest), US-5.1.
*   **Solution**: Use Envelope Encryption. The Block Service generates a Data Key (DK) per file, encrypts the data, and encrypts the DK using a Master Key in KMS. Standard AES-256 is used.
*   **Rationale**: Protecting billions of files with a single key is risky (blast radius). Managing billions of keys manually is complex. Envelope encryption balances security (unique keys) with manageability (central master key).
*   **Trade-off**: Adds a network call to KMS for every file upload/download, adding latency. *Mitigation*: Caching data keys for the duration of a session or use KMS batch operations if available.

**Decision 3.2: Granular ACLs for Sharing**
*   **Driver**: US-4.1 (Share Files), SE-003 (Access Control).
*   **Solution**: Implement an Access Control List (ACL) system where permissions are attached to file/folder IDs for specific User IDs.
*   **Rationale**: Simple RBAC (Admin/User) is insufficient for user-to-user sharing. We need to say "User A grants Read to User B for File X".
*   **Trade-off**: ACL checks on every read can be database-intensive. *Mitigation*: Optimized DB indices.

**Decision 3.3: S3 Lifecycle Policies for Archiving**
*   **Driver**: SC-002 (Storage Capacity), C-3 (Cold Storage).
*   **Solution**: Configure bucket-level lifecycle rules to transition objects to Glacier after 90 days of inactivity (or based on a "deleted/versioned" tag).
*   **Rationale**: Building a custom service to scan 500PB of data to find old files is expensive and error-prone. Cloud providers offer this as a built-in feature ("Serverless" approach).


