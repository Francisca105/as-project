# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001: Storage Server Region Outage

| Element                     | Description                                                                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-001                                                                                                                                             |
| **Quality Attribute** | Availability                                                                                                                                       |
| **Source**            | External Environment (Cloud Provider)                                                                                                              |
| **Stimulus**          | A complete outage occurs in one of the cloud storage regions (e.g., AWS S3 Region failure).                                                        |
| **Artifact**          | File Storage System (S3 Buckets)                                                                                                                  |
| **Environment**       | Normal operation under peak load (10M DAU).                                                                                                        |
| **Response**          | The system redirects file retrieval requests to an available replica so users can continue accessing their files. |
| **Response Measure**  | Zero data loss; Read operations continue with < 1% error rate; Failover occurs within 30 seconds.                                                  |

### QAS-002: Load Balancer Failure

| Element                     | Description                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-002                                                                                                                    |
| **Quality Attribute** | Availability                                                                                                              |
| **Source**            | Internal Fault                                                                                                            |
| **Stimulus**          | The primary load balancer stops responding to heartbeats.                                                                 |
| **Artifact**          | Load Balancer Cluster                                                                                                     |
| **Environment**       | Normal operation.                                                                                                         |
| **Response**          | Traffic is routed to a healthy endpoint so service requests continue to be served. |
| **Response Measure**  | Service downtime is less than 5 seconds; No active user sessions are permanently dropped (clients retry).                 |

### QAS-003: Metadata Database Node Failure

| Element                     | Description                                                                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-003                                                                                                                                                  |
| **Quality Attribute** | Availability                                                                                                                                             |
| **Source**            | Internal System Component                                                                                                                                |
| **Stimulus**          | A web server or metadata database node crashes or becomes unresponsive.                                                                                  |
| **Artifact**          | System (API Servers, Metadata Database)                                                                                                                  |
| **Environment**       | Normal operation under standard load (10M DAU).                                                                                                          |
| **Response**          | Requests for metadata continue to be served by available database instances to avoid user disruption. |
| **Response Measure**  | No service disruption for the user; 99.99% availability is maintained; 0% data loss. |

### QAS-004: Network Connection Drops

| Element                     | Description                                                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | AV-004                                                                                                                                                                     |
| **Quality Attribute** | Availability                                                                                                                                                                |
| **Source**            | User / Network Environment                                                                                                                                                  |
| **Stimulus**          | Network connection drops while a user is uploading a 5GB file.                                                                                                              |
| **Artifact**          | Upload Service                                                                                                                                                              |
| **Environment**       | Unstable network connectivity.                                                                                                                                              |
| **Response**          | An interrupted upload is resumed from the last recorded progress so the user can complete the transfer without restarting. |
| **Response Measure**  | Upload resumes successfully; file integrity is verified; user does not need to re-initiate the process.                                                                     |

---