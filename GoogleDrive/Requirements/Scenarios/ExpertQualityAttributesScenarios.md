# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001: Storage Server Region Outage

| Element                     | Description                                                                                                                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-001                                                                                                                                  |
| **Quality Attribute** | Availability                                                                                                                            |
| **Source**            | External Environment (Cloud Provider)                                                                                                   |
| **Stimulus**          | A complete outage occurs in one of the cloud storage regions (e.g., AWS S3 Region failure).                                             |
| **Artifact**          | File Storage System (S3 Buckets)                                                                                                       |
| **Environment**       | Normal operation under peak load (10 million Daily Active Users (DAU)).                                                                 |
| **Response**          | The system detects the region unavailability and automatically redirects file retrieval requests to the cross-region secondary replica. |
| **Response Measure**  | Zero data loss; Read operations continue with < 1% error rate; Failover occurs within 30 seconds.                                       |

### QAS-002: Load Balancer Failure

| Element                     | Description                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-002                                                                                                                    |
| **Quality Attribute** | Availability                                                                                                              |
| **Source**            | Internal Fault                                                                                                            |
| **Stimulus**          | The primary load balancer stops responding to heartbeats.                                                                 |
| **Artifact**          | Load Balancer Cluster                                                                                                     |
| **Environment**       | Normal operation.                                                                                                         |
| **Response**          | The passive (secondary) load balancer detects the failure via heartbeat monitoring and takes over the virtual IP/traffic. |
| **Response Measure**  | Service downtime is less than 5 seconds; No active user sessions are permanently dropped (clients retry).                 |

### QAS-003: Metadata Database Node Failure

| Element                     | Description                                                                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-003                                                                                                                                                   |
| **Quality Attribute** | Availability                                                                                                                                             |
| **Source**            | Internal System Component                                                                                                                                |
| **Stimulus**          | A web server or metadata database node crashes or becomes unresponsive.                                                                                  |
| **Artifact**          | System (Web Servers, API Servers, Metadata Database)                                                                                                   |
| **Environment**       | Normal operation under peak load (10M DAU).                                                                                                              |
| **Response**          | The load balancer detects the failure and redirects traffic to healthy server instances. The database cluster initiates automatic failover to a replica. |
| **Response Measure**  | No service disruption for the user; 99.99% availability is maintained; 0% data loss.                                                                     |

### QAS-004: Network Connection Drops

| Element                     | Description                                                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-004                                                                                                                                                                      |
| **Quality Attribute** | Availability                                                                                                                                                                |
| **Source**            | User / Network Environment                                                                                                                                                  |
| **Stimulus**          | Network connection drops while a user is uploading a 5GB file.                                                                                                              |
| **Artifact**          | Upload Service                                                                                                                                                              |
| **Environment**       | Unstable network connectivity.                                                                                                                                              |
| **Response**          | The system preserves the state of the uploaded chunks. When the connection is restored, the upload resumes from the last successfully received byte rather than restarting. |
| **Response Measure**  | Upload resumes successfully; file integrity is verified; user does not need to re-initiate the process.                                                                     |

---



## Performance Scenarios

### QAS-005: Delta Sync Efficiency

| Element                     | Description                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | PF-001                                                                                                                     |
| **Quality Attribute** | Performance                                                                                                                |
| **Source**            | Registered User                                                                                                            |
| **Stimulus**          | User modifies a small part of a large existing file (e.g., 1MB change in a 2GB file).                                     |
| **Artifact**          | Block Servers / Synchronization Logic                                                                                      |
| **Environment**       | Normal operation; User is on a metered mobile data connection.                                                             |
| **Response**          | The client calculates the modified blocks and uploads only those specific blocks (delta sync) rather than the entire file. |
| **Response Measure**  | Bandwidth usage is minimized (proportional to change size); Sync completes significantly faster than a full upload.       |

### QAS-006: Peak Traffic Handling

| Element                     | Description                                                                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | PF-002                                                                                                                                                     |
| **Quality Attribute** | Performance                                                                                                                                                |
| **Source**            | User Base (Aggregate)                                                                                                                                     |
| **Stimulus**          | Traffic spikes to Peak Queries Per Second (QPS) (approx. 480 QPS) due to concurrent usage by 10 million DAUs.                                              |
| **Artifact**          | API Servers / Block Servers                                                                                                                                |
| **Environment**       | Peak usage hours.                                                                                                                                          |
| **Response**          | The system processes upload requests and metadata updates without degrading latency.                                                                       |
| **Response Measure**  | Average latency for metadata operations remains < 200ms; No significant degradation in upload/download throughput; File upload throughput remains stable. |

### QAS-007: Real-Time Synchronization

| Element                     | Description                                                                            |
| --------------------------- | -------------------------------------------------------------------------------------- |
| **Scenario ID**       | PF-003                                                                                 |
| **Quality Attribute** | Performance                                                                            |
| **Source**            | Registered User                                                                        |
| **Stimulus**          | User uploads a new file on Device A.                                                   |
| **Artifact**          | Notification Service / Synchronization System                                          |
| **Environment**       | Normal operation; Device B is online.                                                  |
| **Response**          | The system processes the upload and notifies Device B of the new file availability.    |
| **Response Measure**  | The file metadata appears on Device B within seconds (near real-time synchronization). |

---



## Scalability Scenarios

### QAS-008: User Base Growth

| Element                     | Description                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SC-001                                                                                                                                |
| **Quality Attribute** | Scalability                                                                                                                           |
| **Source**            | User Base Growth                                                                                                                      |
| **Stimulus**          | The number of Daily Active Users (DAU) grows from 10 million to 15 million over a 6-month period, generating high concurrent traffic. |
| **Artifact**          | Metadata Database / Web Servers / API Servers / Load Balancers                                                                       |
| **Environment**       | Production environment.                                                                                                               |
| **Response**          | The system scales horizontally by adding more web server instances to the cluster to handle the increased request volume.             |
| **Response Measure**  | The system sustains the load without service interruption; Response times remain within acceptable limits.                            |

### QAS-009: Storage Capacity Expansion

| Element                     | Description                                                                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SC-002                                                                                                                                                     |
| **Quality Attribute** | Scalability                                                                                                                                                |
| **Source**            | System Administrator / Automated Monitor                                                                                                                   |
| **Stimulus**          | Total stored data approaches the current allocated capacity (e.g., reaching 80% of 500 Petabytes (PB)).                                                    |
| **Artifact**          | Storage System / Cold Storage                                                                                                                              |
| **Environment**       | Normal operation with accumulating data.                                                                                                                  |
| **Response**          | The system automatically moves inactive data (cold data) to cheaper storage (Glacier) and provisions additional S3 buckets/shards for new active data.     |
| **Response Measure**  | Storage costs are optimized; Write requests never fail due to "disk full" errors; Storage capacity is not exceeded; System continues to accept new files. |

### QAS-010: New User Registration

| Element                     | Description                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SC-003                                                                                                                     |
| **Quality Attribute** | Scalability                                                                                                                |
| **Source**            | Marketing Campaign / Viral Event                                                                                           |
| **Stimulus**          | A sudden surge in new user sign-ups brings the total user count to 50 million.                                             |
| **Artifact**          | User Management System / Database                                                                                          |
| **Environment**       | Rapid growth phase.                                                                                                        |
| **Response**          | The infrastructure supports the registration and initial storage allocation for the new users without manual intervention. |
| **Response Measure**  | New users can sign up and start using the service immediately; No degradation for existing users.                          |

---



## Security Scenarios

### QAS-011: Data Encryption at Rest

| Element                     | Description                                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-001                                                                                                                                              |
| **Quality Attribute** | Security                                                                                                                                            |
| **Source**            | Malicious Actor (Internal or External)                                                                                                              |
| **Stimulus**          | An attacker gains physical or root access to the underlying cloud storage buckets.                                                                  |
| **Artifact**          | Storage System                                                                                                                    |
| **Environment**       | Normal operation; potentially compromised infrastructure.                                                                                           |
| **Response**          | The attacker attempts to read the file blocks but finds them unintelligible because they are encrypted at rest (in storage) and in transit (HTTPS). |
| **Response Measure**  | 0% data leakage; 100% of stored file blocks are encrypted; Data confidentiality is maintained; No plaintext data is exposed.                        |

### QAS-012: Secure Transmission

| Element                     | Description                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-002                                                                                                                    |
| **Quality Attribute** | Security                                                                                                                  |
| **Source**            | Malicious Actor                                                                                                           |
| **Stimulus**          | An attacker intercepts network traffic between the client and the server (Man-in-the-Middle attack) during a file upload. |
| **Artifact**          | Communication Channel (API/Block Servers)                                                                                 |
| **Environment**       | Public Wi-Fi network.                                                                                                     |
| **Response**          | The system enforces HTTPS/SSL for all data transfers, preventing the attacker from reading or tampering with the data.    |
| **Response Measure**  | Connection is refused if SSL handshake fails; Intercepted data is undecipherable.                                         |

### QAS-013: Access Control

| Element                     | Description                                                                                                     |
| --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-003                                                                                                          |
| **Quality Attribute** | Security                                                                                                        |
| **Source**            | Registered User                                                                                                 |
| **Stimulus**          | User A attempts to access a file that User B has not shared with User A.                                        |
| **Artifact**          | Access Control Module                                                                                           |
| **Environment**       | Normal operation.                                                                                               |
| **Response**          | The system verifies the user's permissions against the file's access control list (ACL) and denies the request. |
| **Response Measure**  | Access is denied; User A receives a 403 Forbidden error; The unauthorized access attempt is logged.             |

### QAS-014: Access Revocation

| Element                     | Description                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Scenario ID**       | SE-004                                                                                                       |
| **Quality Attribute** | Security                                                                                                     |
| **Source**            | Registered User                                                                                              |
| **Stimulus**          | User shares a file with a specific recipient (User C) and later revokes that access.                         |
| **Artifact**          | Authorization System                                                                                         |
| **Environment**       | Normal operation.                                                                                            |
| **Response**          | The system updates the permissions immediately. Subsequent attempts by User C to access the file are denied. |
| **Response Measure**  | Access revocation is effective immediately; User C can no longer view or download the file.                  |

---



## Usability Scenarios

### QAS-015: Conflict Resolution

| Element                     | Description                                                                                                                                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-001                                                                                                                                                                                                                                            |
| **Quality Attribute** | Usability                                                                                                                                                                                                                                         |
| **Source**            | Registered User                                                                                                                                                                                                                                   |
| **Stimulus**          | User attempts to sync a file that has been modified concurrently by another device (Sync Conflict).                                                                                                                                               |
| **Artifact**          | Client Application / Conflict Resolution UI                                                                                                                                                                                                       |
| **Environment**       | Sync process.                                                                                                                                                                                                                                     |
| **Response**          | The system detects the version conflict and presents the user with a choice to keep the local version, the server version, or save both.                                                                                                          |
| **Response Measure**  | User is notified of the conflict immediately upon sync attempt; User can easily resolve the conflict without data loss or confusion; Resolution options are clearly presented; No data is silently overwritten; Resolution takes minimal steps. |

### QAS-016: Upload Progress Feedback

| Element                     | Description                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-002                                                                                                                                |
| **Quality Attribute** | Usability                                                                                                                             |
| **Source**            | Registered User                                                                                                                       |
| **Stimulus**          | User initiates a large file upload (e.g., 5GB).                                                                                      |
| **Artifact**          | Web Interface / Client App                                                                                                            |
| **Environment**       | Upload in progress.                                                                                                                   |
| **Response**          | The system displays a visual progress indicator showing percentage complete and estimated time remaining.                             |
| **Response Measure**  | User is informed of system status; User knows the application is working and not frozen. User receives confirmation upon completion. |

### QAS-017: File List Navigation

| Element                     | Description                                                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-003                                                                                                                              |
| **Quality Attribute** | Usability                                                                                                                           |
| **Source**            | Registered User                                                                                                                     |
| **Stimulus**          | User wants to upload a file from their desktop to the web application.                                                              |
| **Artifact**          | Web Interface                                                                                                                       |
| **Environment**       | Normal operation; User is on the file list view.                                                                                    |
| **Response**          | The system allows the user to drag the file from their operating system and drop it into the browser window to initiate the upload. |
| **Response Measure**  | The interaction is intuitive; upload starts immediately upon drop; no complex navigation required.                                  |
