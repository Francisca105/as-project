# Quality Attribute Scenarios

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
