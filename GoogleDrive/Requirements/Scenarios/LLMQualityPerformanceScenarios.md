# Quality Attribute Scenarios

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
