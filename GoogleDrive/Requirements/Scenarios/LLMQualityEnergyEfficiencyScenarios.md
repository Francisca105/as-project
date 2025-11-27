# Quality Attribute Scenarios

## Energy Efficiency Scenarios

### QAS-001:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Energy Efficiency |
| **Source** | Mobile End User |
| **Stimulus** | User uploads a large file (5–10 GB) from a mobile device running on battery. |
| **Artifact** | Mobile client sync engine, upload pipeline |
| **Environment** | Low-battery mobile device, constrained network |
| **Response** | Client minimizes energy consumption by batching block uploads, reducing radio wake-ups, and throttling upload rate. |
| **Response Measure** | Battery drain reduced by ≥15% compared to continuous full-speed upload; <10% increase in total upload duration. |

---

### QAS-002:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Energy Efficiency |
| **Source** | Multi-Device Sync Engine |
| **Stimulus** | A file is updated on another device. |
| **Artifact** | Background sync module |
| **Environment** | Idle device, low background processing budget |
| **Response** | System synchronizes only delta blocks and avoids unnecessary full-file downloads. |
| **Response Measure** | Network usage reduced by ≥80%; CPU usage reduced by ≥50% during sync operations. |

---

### QAS-003:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Energy Efficiency |
| **Source** | Cloud Operations Team |
| **Stimulus** | System enters off-peak hours with very low activity. |
| **Artifact** | Compute cluster (API servers, block servers) |
| **Environment** | Cloud environment with autoscaling |
| **Response** | System automatically scales down compute instances to a minimal footprint. |
| **Response Measure** | ≥30% reduction in energy consumption; no user-visible latency penalty. |

---

### QAS-004:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Energy Efficiency |
| **Source** | Metadata Service |
| **Stimulus** | A user browses version history for multiple files. |
| **Artifact** | Metadata database and caching layer |
| **Environment** | High-read metadata workloads |
| **Response** | System serves repeated metadata queries from an optimized read cache to minimize compute and I/O. |
| **Response Measure** | 70–90% cache hit rate; metadata request processing energy reduced by ≥60%. |

---

### QAS-005:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-005 |
| **Quality Attribute** | Energy Efficiency |
| **Source** | Notification Delivery Service |
| **Stimulus** | Many users subscribe to file-change updates. |
| **Artifact** | Notification dispatch system |
| **Environment** | High subscription density |
| **Response** | System batches notification checks and uses event-driven delivery instead of constant polling. |
| **Response Measure** | CPU usage reduced by ≥40%; network chatter reduced by ≥70% for subscribed users. |

---

