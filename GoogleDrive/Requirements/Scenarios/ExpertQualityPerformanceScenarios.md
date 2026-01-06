# Quality Attribute Scenarios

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
| **Stimulus**          | Traffic spikes to Peak QPS (approx. 480 QPS) due to concurrent usage by 10 million DAUs.                                                                  |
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
