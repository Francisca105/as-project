# User Stories

## User Stories by Epic

### Epic 1: File Management

#### US-1.1: Upload Files
**As a** User
**I want to** upload files to the cloud storage
**So that** I can store them safely and access them from other locations

**Acceptance Criteria:**
- User can drag and drop files to upload.
- User can upload files up to 10 GB in size.
- System supports simple uploads for small files.
- System supports resumable uploads for large files or unstable networks.

---

#### US-1.2: Download Files
**As a** User
**I want to** download files from the cloud storage
**So that** I can view or edit them on my local device

**Acceptance Criteria:**
- User can select a file to download.
- The file is downloaded with its original name and content.

---

#### US-1.3: Organize Files
**As a** User
**I want to** organize my files into folders (namespaces)
**So that** I can manage my documents efficiently

**Acceptance Criteria:**
- User can create new folders.
- User can move files into folders.
- The directory structure is preserved across sessions.

---

### Epic 2: Synchronization

#### US-2.1: Cross-Device Synchronization
**As a** User with multiple devices
**I want to** have my files automatically synced across all my devices
**So that** I always have access to the latest version of my data regardless of the device I am using

**Acceptance Criteria:**
- When a file is added or modified on one device, it appears on other devices.
- Sync happens automatically without manual intervention.
- Delta sync is used to transfer only modified blocks to save bandwidth.

---

#### US-2.2: Offline Handling
**As a** Mobile or Laptop User
**I want to** have my changes queued when I am offline
**So that** they are automatically synced when I regain internet connectivity

**Acceptance Criteria:**
- Changes made offline are stored locally.
- When the device comes online, the offline backup queue processes the changes.

---

### Epic 3: Collaboration and Sharing

#### US-3.1: Share Files
**As a** User
**I want to** share files with friends, family, and coworkers
**So that** they can access the content I want to distribute

**Acceptance Criteria:**
- User can specify other users to share a file with.
- Shared users gain access to the file.

---

#### US-3.2: Activity Notifications
**As a** User
**I want to** receive notifications when a file is edited, deleted, or shared with me
**So that** I am aware of relevant activities and changes

**Acceptance Criteria:**
- User receives a notification when a shared file is modified by another user.
- User receives a notification when a file is shared with them.

---

### Epic 4: Version Control

#### US-4.1: View File Revisions
**As a** User
**I want to** view the revision history of a file
**So that** I can see previous versions or recover data if needed

**Acceptance Criteria:**
- User can see a list of past versions of a file.
- User can identify when a version was created.

---

### Epic 5: Security and Reliability

#### US-5.1: Data Encryption
**As a** Security-conscious User
**I want to** have my files encrypted in storage
**So that** my personal data is protected from unauthorized access

**Acceptance Criteria:**
- Files are encrypted before being stored in the cloud.
- Files are decrypted upon download by the authorized user.

---
