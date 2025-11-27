# User Stories

## User Stories by Epic

### Epic 1: File Management

#### US-1.1:

**As a** user
**I want to** upload files of any type up to 10 GB
**So that** I can store my files safely in the cloud

**Acceptance Criteria:**

* User can upload small files using simple upload.
* User can resume interrupted uploads.
* The system registers file metadata after upload.
* The system validates file integrity after storage.

---

#### US-1.2:

**As a** user
**I want to** download any previously uploaded file
**So that** I can access my files from any device

**Acceptance Criteria:**

* User can download the complete file.
* The file is correctly reconstructed from its blocks.
* The system validates file integrity upon reconstruction.

---

#### US-1.3:

**As a** user
**I want to** view previous versions of my files
**So that** I can revert changes or audit modifications

**Acceptance Criteria:**

* User can view the full list of versions.
* User can restore any previous version.
* The system maintains version history according to retention policy.

---

### Epic 2: Synchronization & Sharing

#### US-2.1:

**As a** multi-device user
**I want to** have my files automatically synced across all my devices
**So that** I always access the most recent version

**Acceptance Criteria:**

* File changes are detected automatically.
* Only modified blocks are transmitted (delta sync).
* Conflicts produce separate versions for manual resolution.

---

#### US-2.2:

**As a** user
**I want to** share files with others
**So that** collaborators can view or edit my content

**Acceptance Criteria:**

* User can define permissions (view/edit).
* Recipients receive immediate notifications.
* Permissions apply correctly across all devices.

---

#### US-2.3:

**As a** user
**I want to** receive notifications when files I own or follow are modified
**So that** I remain aware of changes made by others or from my other devices

**Acceptance Criteria:**

* Notifications are delivered via long polling.
* Offline users receive notifications upon reconnection.
* Each event triggers exactly one notification.

---
