# User Stories

## User Stories by Epic

### Epic 1: Core File Management

#### US-1.1: Upload Files
**As a** Registered User  
**I want to** upload files to the system
**So that** I can safely store and access my files in the cloud from any device


**Acceptance Criteria:**
- The user can use the system as a mobile app or a web app 
- The user can upload files via drag and drop or file selection.
- The system suppozrts any file type.
- The system enforces a 10 GB file size limit.
- The user receives visual feedback on upload progress.
- The system supports simple uploads for small files.
- The system supports resumable uploads when the file size is large and there is a high chance of network interruption.

---

#### US-1.2: Download Files
**As a** Registered User  
**I want to** download my stored files to my local device  
**So that** I can access and use my content offline or in other applications

**Acceptance Criteria:**
- The user can initiate a download for any file they have access to.
- The downloaded file retains its original name, format, and content integrity.
- The system handles downloads securely via HTTPS.

---

#### US-1.3: Organize Files
**As a** Registered User  
**I want to** organize my files into folders and namespaces  
**So that** I can manage my data structure efficiently

**Acceptance Criteria:**
- The user can create nested directories/folders.
- The user can move files between folders.
- The system maintains the directory structure across sessions.

---

### Epic 2: Synchronization and Consistency

#### US-2.1: Cross-Device Synchronization
**As a** Registered User with multiple devices  
**I want to** have files added or modified on one device automatically appear on my other devices  
**So that** I have a consistent view of my data everywhere

**Acceptance Criteria:**
- Changes made on one client are propagated to other active clients.
- The system uses delta sync to transfer only modified blocks to save bandwidth.
- Synchronization happens in the background without blocking user interaction.

#### US-2.2: Conflict Resolution
**As a** Registered User  
**I want to** be informed if a file has been modified concurrently on another device  
**So that** I can resolve conflicts and choose the correct version of the data

**Acceptance Criteria:**
- The system detects concurrent modifications to the same file.
- The user is presented with both the local and server versions in case of a conflict.
- The user can choose to keep the local version, the server version, or both.

---

### Epic 3: Version Control

#### US-3.1: View File Revisions
**As a** Registered User  
**I want to** view the history of changes made to a file  
**So that** I can see who changed what and when

**Acceptance Criteria:**
- The user can access a list of past versions for a specific file.
- Each version entry displays the timestamp and the user who made the change.

#### US-3.2: Restore Previous Versions
**As a** Registered User  
**I want to** restore a file to a previous version  
**So that** I can recover data lost or corrupted by recent edits

**Acceptance Criteria:**
- The user can select a previous version from the history.
- Restoring a version makes it the current active version of the file.
- The restoration process does not delete the history of subsequent changes (it adds a new version).

---

### Epic 4: Collaboration and Sharing

#### US-4.1: Share Files
**As a** Registered User  
**I want to** share files with friends, family, and coworkers  
**So that** they can access specific content without needing my credentials

**Acceptance Criteria:**
- The user can grant access rights to specific other users.
- Shared files appear in the recipient's view.
- Access can be revoked by the owner.

#### US-4.2: Activity Notifications
**As a** Registered User  
**I want to** receive notifications when a file is edited, deleted, or shared with me  
**So that** I am aware of relevant activity in my shared workspace

**Acceptance Criteria:**
- The user receives a notification when a shared file is modified by another user.
- The user receives a notification when a new file is shared with them.
- Notifications are delivered in near real-time when the user is online.

---

### Epic 5: Security and Privacy

#### US-5.1: Data Encryption
**As a** Security-Conscious User  
**I want to** have my files encrypted in storage  
**So that** my personal data remains private even if the physical storage is compromised

**Acceptance Criteria:**
- Files are encrypted before being stored in the cloud storage system.
- Decryption occurs transparently to the user upon download.
- Metadata and file content are protected.
- File uploads are transmitted over secure channels (HTTPS).