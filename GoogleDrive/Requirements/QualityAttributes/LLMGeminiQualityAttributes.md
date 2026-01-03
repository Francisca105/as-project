# Quality Attributes / Non-Functional Requirements

## Quality Attributes

### QA-1: Availability
- Description: The system must be highly available to ensure users can access, upload, and download their files from any device at any time. The design must account for potential server failures or network issues to prevent service disruptions, aiming for high uptime consistent with industry standards for cloud storage.

### QA-2: Performance
- Description: The system must support fast synchronization speeds and low-latency file operations. It needs to handle the upload and download of files up to 10 GB efficiently. Critical performance aspects include minimizing bandwidth usage through delta sync and ensuring real-time notifications for collaboration features.

### QA-3: Security
- Description: The system must ensure the confidentiality and integrity of user data. All files must be encrypted at rest within the storage infrastructure and during transmission (HTTPS). Additionally, the system must enforce strict access controls to manage file sharing and permissions securely.

### QA-4: Reliability
- Description: Data durability is paramount; the system must ensure that data loss is effectively impossible. Once a file is uploaded, it must be reliably stored and retrievable, utilizing redundancy and replication strategies to protect against hardware failures or corruption.

### QA-5: Scalability
- Description: The architecture must support horizontal scalability to accommodate rapid growth in the user base (targeting 10 million Daily Active Users) and the corresponding increase in storage requirements (estimated at 500 PB) and request traffic (QPS), without degrading performance.
