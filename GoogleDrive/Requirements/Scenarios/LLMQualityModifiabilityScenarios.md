# Quality Attribute Scenarios

## Modifiability Scenarios

### QAS-001:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Modifiability |
| **Source** | System Architect |
| **Stimulus** | A new requirement demands support for client-side encryption before file upload. |
| **Artifact** | Upload pipeline, block server logic |
| **Environment** | Normal development cycle |
| **Response** | System integrates the optional client-side encryption layer without modifying existing upload or block server components. |
| **Response Measure** | Change implemented in < 2 weeks; < 10% of modules require modification. |

---

### QAS-002:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Modifiability |
| **Source** | Product Owner |
| **Stimulus** | A new notification channel (e.g., WebSocket or push notifications) must be added. |
| **Artifact** | Notification service |
| **Environment** | Existing long-poll architecture |
| **Response** | Notification service is extended via plug-in architecture without modifying core sync logic. |
| **Response Measure** | Integration completed in < 1 sprint; no breaking changes to client APIs. |

---

### QAS-003:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Modifiability |
| **Source** | Developer |
| **Stimulus** | File sharing permissions must support granular, multi-level access (e.g., read-only, comment-only, edit). |
| **Artifact** | Sharing and authorization subsystem |
| **Environment** | Running production environment |
| **Response** | System updates permissions schemas and APIs with backward compatibility for existing shares. |
| **Response Measure** | < 5% of existing code is updated; zero downtime deployment. |

---

### QAS-004:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-004 |
| **Quality Attribute** | Modifiability |
| **Source** | Operations Team |
| **Stimulus** | Need to introduce a new cold storage provider for cost optimization. |
| **Artifact** | Storage abstraction layer |
| **Environment** | Multi-cloud environment |
| **Response** | New storage backend is integrated through the storage abstraction API without changing block servers. |
| **Response Measure** | Integration completed in < 4 weeks; 0 changes to block server code. |

---

### QAS-005:
| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-005 |
| **Quality Attribute** | Modifiability |
| **Source** | Developer |
| **Stimulus** | Need to upgrade the database schema to support additional metadata fields. |
| **Artifact** | Metadata database and API servers |
| **Environment** | Continuous operation, ACID transactions |
| **Response** | Schema migration is performed using backward-compatible rolling updates; old and new versions coexist during the transition. |
| **Response Measure** | Migration executed with zero downtime; < 1% performance degradation during upgrade. |

---