# Quality Attribute Scenarios

## Usability Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Usability |
| **Source** | Registered User |
| **Stimulus** | User wants to upload a file from their desktop to the web application. |
| **Artifact** | Web Interface |
| **Environment** | Normal operation; User is on the file list view. |
| **Response** | The system allows the user to drag the file from their operating system and drop it into the browser window to initiate the upload. |
| **Response Measure** | The interaction is intuitive; upload starts immediately upon drop; no complex navigation required. |

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Usability |
| **Source** | Registered User |
| **Stimulus** | User initiates a large file upload (e.g., 2GB). |
| **Artifact** | User Interface (Web/Mobile) |
| **Environment** | Upload in progress. |
| **Response** | The system displays a clear progress bar indicating the percentage completed and estimated time remaining. |
| **Response Measure** | User is informed of system status; User knows the application is working and not frozen. |

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Usability |
| **Source** | System / Synchronization Engine |
| **Stimulus** | A synchronization conflict is detected for a file modified concurrently on two devices. |
| **Artifact** | Conflict Resolution Interface |
| **Environment** | Sync process. |
| **Response** | The system notifies the user of the conflict and presents a clear interface showing both versions (local and server), allowing the user to select which one to keep or to keep both. |
| **Response Measure** | User can easily resolve the conflict without data loss or confusion; Resolution takes minimal steps. |
