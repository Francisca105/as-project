# Quality Attribute Scenarios

## Reliability Scenarios

### QAS-001:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Reliability |
| **Source** | End User |
| **Stimulus** | User uploads a file, but the network connection becomes intermittent. |
| **Artifact** | Upload pipeline, resumable upload mechanism |
| **Environment** | Unstable network connection |
| **Response** | System resumes upload from the last confirmed block without data corruption or duplication. |
| **Response Measure** | 0 corrupted blocks; upload resumes within < 2 seconds after reconnect. |

---

### QAS-002:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Reliability |
| **Source** | Block Server |
| **Stimulus** | A block server fails during a high-load sync operation. |
| **Artifact** | Block server pool |
| **Environment** | Heavy sync traffic |
| **Response** | Another block server takes over processing; incomplete block operations are retried automatically. |
| **Response Measure** | Sync completion success rate = 100%; retry latency < 3 seconds. |

---

### QAS-003:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Reliability |
| **Source** | Metadata Database |
| **Stimulus** | A write operation is interrupted due to a database node crash. |
| **Artifact** | Metadata database with ACID guarantees |
| **Environment** | High read/write concurrency |
| **Response** | Transaction is rolled back safely; client receives consistent error; system retries without violating consistency. |
| **Response Measure** | 0 inconsistent records; recovery < 5 seconds. |

---

### QAS-004:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Reliability |
| **Source** | Cloud Storage System |
| **Stimulus** | A regional outage occurs while retrieving file blocks. |
| **Artifact** | Multi-region replicated cloud storage |
| **Environment** | Storage region unavailable |
| **Response** | Blocks are automatically retrieved from a replicated region without data loss. |
| **Response Measure** | Data durability maintained at 11 nines; failover < 3 seconds. |

---

### QAS-005:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-005 |
| **Quality Attribute** | Reliability |
| **Source** | End User |
| **Stimulus** | User tries to open a file immediately after it has been updated on another device. |
| **Artifact** | Sync and metadata update system |
| **Environment** | Normal cross-device usage |
| **Response** | System serves the latest version consistently and prevents stale reads. |
| **Response Measure** | Latest metadata always delivered (< 200 ms freshness); 0 stale reads. |

---