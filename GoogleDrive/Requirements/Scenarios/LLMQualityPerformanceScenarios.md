# Quality Attribute Scenarios

## Performance Scenarios

### QAS-001:

| Element               | Description                                                                                                |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-001                                                                                                    |
| **Quality Attribute** | Performance                                                                                                |
| **Source**            | End User                                                                                                   |
| **Stimulus**          | User uploads a large file (10 GB).                                                                         |
| **Artifact**          | Upload pipeline (client → block server → cloud storage)                                                    |
| **Environment**       | Normal operating conditions; moderate concurrency                                                          |
| **Response**          | System chunks, compresses, encrypts, and uploads blocks efficiently with minimal latency.                  |
| **Response Measure**  | End‑to‑end upload throughput ≥ 80% of available network bandwidth; upload session initialization < 500 ms. |

---

### QAS-002:

| Element               | Description                                                            |
| --------------------- | ---------------------------------------------------------------------- |
| **Scenario ID**       | QAS-002                                                                |
| **Quality Attribute** | Performance                                                            |
| **Source**            | User Device                                                            |
| **Stimulus**          | Device requests metadata for a folder containing thousands of files.   |
| **Artifact**          | Metadata database and metadata cache                                   |
| **Environment**       | High read concurrency                                                  |
| **Response**          | System retrieves metadata quickly using caching and optimized queries. |
| **Response Measure**  | Metadata retrieval < 200 ms for 95th percentile requests.              |

---

### QAS-003:

| Element               | Description                                                                             |
| --------------------- | --------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-003                                                                                 |
| **Quality Attribute** | Performance                                                                             |
| **Source**            | Collaborator                                                                            |
| **Stimulus**          | Collaborator downloads a shared file composed of many blocks.                           |
| **Artifact**          | Block servers and cloud storage                                                         |
| **Environment**       | Regionally distributed storage; concurrent access                                       |
| **Response**          | Blocks are retrieved and streamed efficiently to reconstruct the file.                  |
| **Response Measure**  | Block retrieval and reconstruction < 1.5× the file size divided by available bandwidth. |

---

### QAS-004:

| Element               | Description                                                               |
| --------------------- | ------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-004                                                                   |
| **Quality Attribute** | Performance                                                               |
| **Source**            | Notification Service                                                      |
| **Stimulus**          | Rapid succession of file updates triggers a high volume of notifications. |
| **Artifact**          | Notification service (long polling)                                       |
| **Environment**       | Sudden spike in update activity                                           |
| **Response**          | System processes and delivers notifications without noticeable delay.     |
| **Response Measure**  | Notification delivery < 1 second for 99% of events.                       |

---

### QAS-005:

| Element               | Description                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-005                                                                                                       |
| **Quality Attribute** | Performance                                                                                                   |
| **Source**            | End User                                                                                                      |
| **Stimulus**          | User modifies a file and expects delta‑sync to update other devices.                                          |
| **Artifact**          | Block server delta‑sync logic                                                                                 |
| **Environment**       | Normal sync operations                                                                                        |
| **Response**          | Only modified blocks are processed and transferred, minimizing network usage.                                 |
| **Response Measure**  | Sync propagation < 500 ms after upload completion; transferred data reduced > 70% compared to full‑file sync. |

---
