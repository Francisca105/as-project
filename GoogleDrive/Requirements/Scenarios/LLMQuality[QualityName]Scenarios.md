# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001: Storage Server Region Outage

| Element | Description |
|---------|-------------|
| **Scenario ID** | AV-001 |
| **Quality Attribute** | Availability |
| **Source** | External Environment (Cloud Provider) |
| **Stimulus** | A complete outage occurs in one of the cloud storage regions (e.g., AWS S3 Region failure). |
| **Artifact** | Storage System (S3 Buckets) |
| **Environment** | Normal operation under peak load (10M DAU). |
| **Response** | The system detects the unavailability and automatically redirects file retrieval requests to the cross-region replica. |
| **Response Measure** | Zero data loss; Read operations continue with < 1% error rate; Failover occurs within 30 seconds. |

### QAS-002: Load Balancer Failure

| Element | Description |
|---------|-------------|
| **Scenario ID** | AV-002 |
| **Quality Attribute** | Availability |
| **Source** | Internal Fault |
| **Stimulus** | The primary load balancer stops responding to heartbeats. |
| **Artifact** | Load Balancer Cluster |
| **Environment** | Normal operation. |
| **Response** | The passive (secondary) load balancer detects the failure via heartbeat monitoring and takes over the virtual IP/traffic. |
| **Response Measure** | Service downtime is less than 5 seconds; No active user sessions are permanently dropped (clients retry). |

---

## Performance Scenarios

### QAS-003: Delta Sync Efficiency

| Element | Description |
|---------|-------------|
| **Scenario ID** | PF-001 |
| **Quality Attribute** | Performance |
| **Source** | Registered User |
| **Stimulus** | User modifies a small part of a large file (e.g., 1MB change in a 2GB file) on a local device. |
| **Artifact** | Block Servers / Synchronization Logic |
| **Environment** | User is on a mobile data connection with limited bandwidth. |
| **Response** | The client calculates the modified blocks and uploads only those specific blocks (delta sync) rather than the entire file. |
| **Response Measure** | Upload volume is proportional to the change size (approx. 1MB + metadata overhead), not the file size; Sync completes in < 10 seconds. |

### QAS-004: Peak Traffic Handling

| Element | Description |
|---------|-------------|
| **Scenario ID** | PF-002 |
| **Quality Attribute** | Performance |
| **Source** | User Base |
| **Stimulus** | Traffic spikes to Peak QPS (approx. 480 QPS) due to concurrent uploads. |
| **Artifact** | API Servers / Block Servers |
| **Environment** | Peak usage hours. |
| **Response** | The system processes upload requests and metadata updates without degrading latency. |
| **Response Measure** | 95th percentile latency for metadata operations remains < 200ms; File upload throughput remains stable. |

---

## Security Scenarios

### QAS-005: Data Encryption at Rest

| Element | Description |
|---------|-------------|
| **Scenario ID** | SE-001 |
| **Quality Attribute** | Security |
| **Source** | Malicious Actor (Internal or External) |
| **Stimulus** | An attacker gains physical or root access to the underlying cloud storage buckets. |
| **Artifact** | Stored File Blocks |
| **Environment** | Compromised storage infrastructure. |
| **Response** | The attacker attempts to read the file blocks but finds them unintelligible because they are encrypted. |
| **Response Measure** | 100% of stored file blocks are encrypted; Data confidentiality is maintained; No plaintext data is exposed. |

### QAS-006: Secure Transmission

| Element | Description |
|---------|-------------|
| **Scenario ID** | SE-002 |
| **Quality Attribute** | Security |
| **Source** | Malicious Actor |
| **Stimulus** | An attacker intercepts network traffic between the client and the server (Man-in-the-Middle attack) during a file upload. |
| **Artifact** | Communication Channel (API/Block Servers) |
| **Environment** | Public Wi-Fi network. |
| **Response** | The system enforces HTTPS/SSL for all data transfers, preventing the attacker from reading or tampering with the data. |
| **Response Measure** | Connection is refused if SSL handshake fails; Intercepted data is undecipherable. |

---

## Usability Scenarios

### QAS-007: Conflict Resolution

| Element | Description |
|---------|-------------|
| **Scenario ID** | US-001 |
| **Quality Attribute** | Usability |
| **Source** | Registered User |
| **Stimulus** | User attempts to sync a file that has been modified concurrently by another device (Sync Conflict). |
| **Artifact** | Client Application / Conflict Resolution UI |
| **Environment** | Normal operation, multi-device usage. |
| **Response** | The system detects the version conflict and presents the user with a choice to keep the local version, the server version, or save both. |
| **Response Measure** | User is notified of the conflict immediately upon sync attempt; Resolution options are clearly presented; No data is silently overwritten. |

### QAS-008: Upload Progress Feedback

| Element | Description |
|---------|-------------|
| **Scenario ID** | US-002 |
| **Quality Attribute** | Usability |
| **Source** | Registered User |
| **Stimulus** | User initiates a drag-and-drop upload of a large file (e.g., 5GB). |
| **Artifact** | Web Interface / Client App |
| **Environment** | Normal operation. |
| **Response** | The system displays a visual progress indicator showing percentage complete and estimated time remaining. |
| **Response Measure** | Progress bar updates at least every 2 seconds; User receives confirmation upon completion. |

---

## Scalability Scenarios

### QAS-009: User Base Growth

| Element | Description |
|---------|-------------|
| **Scenario ID** | SC-001 |
| **Quality Attribute** | Scalability |
| **Source** | Business Growth |
| **Stimulus** | The number of Daily Active Users (DAU) grows from 10 million to 15 million over a 6-month period. |
| **Artifact** | Metadata Database / API Servers |
| **Environment** | Production environment. |
| **Response** | The system architecture allows for adding more API servers behind the load balancer and sharding the metadata database further without architectural refactoring. |
| **Response Measure** | System capacity increases linearly with added hardware; No downtime required for scaling operations. |

### QAS-010: Storage Capacity Expansion

| Element | Description |
|---------|-------------|
| **Scenario ID** | SC-002 |
| **Quality Attribute** | Scalability |
| **Source** | System Administrator / Automated Monitor |
| **Stimulus** | Total stored data approaches the current allocated capacity (e.g., reaching 80% of 500PB). |
| **Artifact** | Storage System / Cold Storage |
| **Environment** | Normal operation. |
| **Response** | The system automatically moves inactive data (cold data) to cheaper storage (Glacier) and provisions additional S3 buckets/shards for new active data. |
| **Response Measure** | Storage costs are optimized; Write requests never fail due to "disk full" errors. |