# Round 3: Security, Sharing, and Data Lifecycle

## Step 1: Review Inputs

**Purpose of the design round**: Incorporate comprehensive security (encryption in transit and at rest), enable collaboration (file sharing with granular permissions), and manage storage costs (automated archival to cold storage), building on the synchronization and metadata flows established in Rounds 1–2.

**Primary functional requirements (User Stories)**
* **US-4.1: Share Files (P1)** – Users can grant access rights (Viewer/Editor) to other users.
* **US-5.1: Data Encryption (P1)** – Files stored must be encrypted; decryption occurs on download.

**Primary quality attribute scenarios**
* **SE-001: Data Encryption at Rest (P1)** – 0% leakage if physical storage is compromised.
* **SE-002: Secure Transmission (P1)** – All traffic is over HTTPS/TLS.
* **SE-003: Access Control (P1)** – Users can only access files they are authorized for (ACL enforced each request).
* **SE-004: Access Revocation (P1)** – Revocation immediately prevents download/view.
* **SC-002: Storage Capacity Expansion (P1)** – Cold/inactive data automatically moves to Glacier.

**Constraints (from Case Study and prior work)**
* **C-2: Encryption** – Encrypt in transit (TLS) and at rest.
* **C-3: Storage Infrastructure** – Active blocks in S3; cold data in Glacier.
* **C-5: Strong Consistency** – Metadata operations are ACID and cache invalidations on write.
* **C-6: Security** – Authentication required; HTTPS mandatory.
* **C-10: Sync Logic** – Delta sync, resumable uploads (from Round 2) remain intact.

## Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration Goal**: Refine the existing architecture to add envelope encryption for blocks, enforce resource-based ACLs for sharing, and establish automated lifecycle policies to control costs, while preserving strong consistency and sync performance.

**Architectural Drivers to Address**
* **US-4.1**, **US-5.1**
* **SE-001**, **SE-002**, **SE-003**, **SE-004**
* **SC-002**
* **C-2**, **C-3**, **C-6**

## Step 3: Choose One or More Elements of the System to Refine

**Modules**
* **Block Service Module** – Add Encryption Service and KMS integration; ensure decrypt on read.
* **API Service Module** – Add AccessControlManager and SharingService; enforce ACLs on every operation; handle revocation.
* **Data Access (Metadata DB)** – Extend schema with `permissions` (ACLs), optional `storage_class`/`is_archived` flags.

**Components-and-Connectors**
* **Key Management Service (KMS)** – External managed service for key generation, encryption, and rotation.
* **Cloud Storage (S3)** – Configure lifecycle policies to transition cold objects to Glacier per policy.
* **Notification Service** – Unchanged pattern (long polling) but will also emit share/revoke notifications.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

**Security: Envelope Encryption (SE-001, US-5.1)**
* Each block is encrypted with a unique Data Encryption Key (DEK).
* DEK is encrypted with a Master Key (MK) in KMS; store `{EncryptedData, EncryptedDEK}` with the object.
* Rationale: Minimize blast radius; simplify rotation; align with case study’s “block servers encrypt” directive.

**Authorization: Resource-Based ACLs (SE-003, US-4.1)**
* Maintain `permissions(file_id, user_id, role)` with roles {OWNER, EDITOR, VIEWER}.
* Enforce on every metadata and data access path (API-mediated download URLs).

**Lifecycle: Cloud-Native Policies (SC-002)**
* Use S3 Lifecycle Rules to auto-transition objects to Glacier after N days of inactivity or based on tags.
* Track `storage_class` in metadata for UX and restore workflows.

**Trade-offs & Notes**
* Encryption vs. Deduplication: Standard envelope encryption may reduce cross-user dedup efficiency if re-encryption changes ciphertext. We prioritize confidentiality (SE-001). Dedup remains within a user/file-version context. Future work: evaluate convergent encryption with its security implications.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

**1) Block Service: Encryption Handler & KMS Connector**
* Responsibilities: Hash, compress, encrypt blocks; request DEK from KMS (GenerateDataKey); store EncryptedDEK with object; decrypt on read via KMS.
* Interfaces:
  - `PUT /blocks/{hash}` – Body: raw bytes; Behavior: compute hash H, if missing then encrypt with DEK, store `{EncData, EncDEK}` in S3 under key H.
  - `GET /blocks/{hash}` – Behavior: fetch `{EncData, EncDEK}`, call KMS to decrypt DEK, decrypt and stream to client.

**2) API Service: AccessControl & Sharing**
* Responsibilities: Authenticate, authorize per ACL; manage share/revoke; ensure revocation propagates immediately (cache invalidation).
* Interfaces:
  - `POST /files/{id}/share` – `{ target_user, role }` – OWNER/EDITOR only.
  - `POST /files/{id}/revoke` – `{ target_user }` – OWNER only.
  - `GET /files/{id}` / `GET /files/{id}/download` – Enforce ACL before returning metadata or signed URLs.

**3) Metadata DB: Schema Updates**
* `permissions(file_id FK, user_id FK, role ENUM[OWNER, EDITOR, VIEWER], UNIQUE(file_id, user_id))`.
* `files` additions: `storage_class` (STANDARD, GLACIER, …), `is_archived` (bool) for UI.

**4) Lifecycle Management**
* Configure S3 Lifecycle: e.g., transition to Glacier after 90 days; optionally tag objects for early transition.
* Daily job (optional) reads S3 Inventory to sync `storage_class` into Metadata DB for UX.

## Step 6: Sketch Views and Record Design Decisions

### Sequence: Secure Block Upload (Envelope Encryption)
```mermaid
sequenceDiagram
    participant C as Client
    participant B as Block Service
    participant K as KMS
    participant S as S3

    C->>B: PUT /blocks (RawBytes)
    Note over B: Compute Hash (H)
    B->>K: GenerateDataKey(MasterKeyID)
    K-->>B: {DEK(Plain), DEK(Encrypted)}
    B->>B: Encrypt(RawBytes, DEK(Plain)) => EncData
    B->>S: PutObject(Key=H, Body=EncData, Meta={EncDEK})
    S-->>B: 200 OK
    B-->>C: 200 OK (Hash=H)
```

### Sequence: Share File (ACL)
```mermaid
sequenceDiagram
    participant Owner
    participant API as API Service
    participant DB as Metadata DB
    participant Notif as Notification Svc

    Owner->>API: POST /files/{id}/share {target, role}
    API->>DB: Verify Owner permission
    API->>DB: INSERT permissions(file_id, user_id, role)
    DB-->>API: Success
    API->>Notif: Publish FileShared(target, file_id)
    API-->>Owner: 200 OK
```

### Sequence: Revoke Access (Immediate Effect)
```mermaid
sequenceDiagram
    participant Owner
    participant API as API Service
    participant DB as Metadata DB
    participant Notif as Notification Svc

    Owner->>API: POST /files/{id}/revoke {target}
    API->>DB: Verify Owner permission
    API->>DB: DELETE FROM permissions WHERE file_id AND user_id
    API->>API: Invalidate any cached ACL entries for file_id
    API->>Notif: Publish AccessRevoked(target, file_id)
    API-->>Owner: 200 OK
```

### Design Decisions
1. **Envelope Encryption with KMS** – Satisfies SE-001/US-5.1; introduces KMS RTT. Mitigation: minimize calls, short-lived in-memory DEK handling.
2. **Resource-Based ACLs** – Satisfies US-4.1/SE-003; DB index + caching to minimize latency; strict cache invalidation on write (C-5).
3. **S3 Lifecycle Policies** – Satisfies SC-002; reduces operational complexity vs custom archiver.
4. **Strong Consistency Preserved** – Continue ACID writes for metadata; invalidate caches on writes to avoid stale ACLs (C-5).

## Step 7: Perform Analysis of Current Design and Review Iteration Goal

**Against Drivers**
* **US-5.1 / SE-001**: All blocks encrypted at rest with per-object DEKs, MK in KMS.
* **SE-002**: TLS enforced on all endpoints; no change needed from Rounds 1–2.
* **US-4.1 / SE-003 / SE-004**: ACLs enforced on read/write; revoke flow invalidates cache and notifies clients.
* **SC-002**: Lifecycle policies transition objects; metadata reflects `storage_class` for UX.

**Risks & Mitigations**
* KMS latency on hot paths – consider connection pooling and limited key caching during a request.
* Deduplication efficiency may drop across users – acceptable trade-off for confidentiality; monitor S3 costs.
* Revocation race windows (cached permissions) – mitigate with short TTLs and explicit cache busting on writes.

**Outcome**: The iteration goal is met. Security, sharing, and lifecycle are integrated without disrupting synchronization correctness or strong consistency from prior rounds.