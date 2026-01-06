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
