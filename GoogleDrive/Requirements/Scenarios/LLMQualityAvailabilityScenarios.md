# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001:

| Element               | Description                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-001                                                                                      |
| **Quality Attribute** | Availability                                                                                 |
| **Source**            | End User                                                                                     |
| **Stimulus**          | An API server becomes unavailable during file upload.                                        |
| **Artifact**          | API server cluster, load balancer                                                            |
| **Environment**       | Normal operation with active user sessions                                                   |
| **Response**          | Load balancer reroutes traffic to healthy servers; upload session resumes without data loss. |
| **Response Measure**  | Failover completed within < 2 seconds; zero corrupted uploads.                               |

---

### QAS-002:

| Element               | Description                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------ |
| **Scenario ID**       | QAS-002                                                                                    |
| **Quality Attribute** | Availability                                                                               |
| **Source**            | User Device                                                                                |
| **Stimulus**          | Client requests metadata while the metadata database master fails.                         |
| **Artifact**          | Metadata database cluster                                                                  |
| **Environment**       | High read/write concurrency                                                                |
| **Response**          | A replica is promoted to master and metadata queries continue without user-visible errors. |
| **Response Measure**  | Recovery time < 5 seconds; no inconsistent metadata returned.                              |

---

### QAS-003:

| Element               | Description                                                                                         |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-003                                                                                             |
| **Quality Attribute** | Availability                                                                                        |
| **Source**            | Collaborator                                                                                        |
| **Stimulus**          | A collaborator attempts to download a shared file while a storage region is experiencing an outage. |
| **Artifact**          | Cloud storage system with cross-region replication                                                  |
| **Environment**       | Regional outage affecting availability zone                                                         |
| **Response**          | System retrieves file blocks from replicated region without user intervention.                      |
| **Response Measure**  | File access delay < 3 seconds compared to normal latency.                                           |

---

### QAS-004:

| Element               | Description                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-004                                                                                  |
| **Quality Attribute** | Availability                                                                             |
| **Source**            | Notification Service                                                                     |
| **Stimulus**          | Notification service instance crashes while delivering change events.                    |
| **Artifact**          | Notification service cluster (long polling)                                              |
| **Environment**       | Active synchronization events                                                            |
| **Response**          | Clients transparently reconnect to another instance; queued notifications are delivered. |
| **Response Measure**  | No more than one missed notification per client; reconnection < 1 second.                |

---

### QAS-005:

| Element               | Description                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-005                                                                                      |
| **Quality Attribute** | Availability                                                                                 |
| **Source**            | End User                                                                                     |
| **Stimulus**          | User attempts to sync a file during a block server failure.                                  |
| **Artifact**          | Block server pool                                                                            |
| **Environment**       | Heavy upload/sync operations                                                                 |
| **Response**          | Another block server processes remaining blocks; sync proceeds without user-visible failure. |
| **Response Measure**  | Sync delay < 5 seconds; no lost or duplicated blocks.                                        |

---
