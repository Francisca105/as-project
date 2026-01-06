# Quality Attribute Scenarios

## Usability Scenarios

### QAS-015: Conflict Resolution

| Element                     | Description                                                                                                                                                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-001                                                                                                                                                                                                                                            |
| **Quality Attribute** | Usability                                                                                                                                                                                                                                         |
| **Source**            | Registered User                                                                                                                                                                                                                                   |
| **Stimulus**          | User attempts to sync a file that has been modified concurrently by another device (Sync Conflict).                                                                                                                                               |
| **Artifact**          | Client Application / Conflict Resolution UI                                                                                                                                                                                                       |
| **Environment**       | Sync process.                                                                                                                                                                                                                                     |
| **Response**          | The system detects the version conflict and presents the user with a choice to keep the local version, the server version, or save both.                                                                                                          |
| **Response Measure**  | User is notified of the conflict immediately upon sync attempt; User can easily resolve the conflict without data loss or confusion; Resolution options are clearly presented; No data is silently overwritten; Resolution takes minimal steps. |

### QAS-016: Upload Progress Feedback

| Element                     | Description                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-002                                                                                                                                |
| **Quality Attribute** | Usability                                                                                                                             |
| **Source**            | Registered User                                                                                                                       |
| **Stimulus**          | User initiates a large file upload (e.g., 5GB).                                                                                      |
| **Artifact**          | Web Interface / Client App                                                                                                            |
| **Environment**       | Upload in progress.                                                                                                                   |
| **Response**          | The system displays a visual progress indicator showing percentage complete and estimated time remaining.                             |
| **Response Measure**  | User is informed of system status; User knows the application is working and not frozen. User receives confirmation upon completion. |

### QAS-017: File List Navigation

| Element                     | Description                                                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-003                                                                                                                              |
| **Quality Attribute** | Usability                                                                                                                           |
| **Source**            | Registered User                                                                                                                     |
| **Stimulus**          | User wants to upload a file from their desktop to the web application.                                                              |
| **Artifact**          | Web Interface                                                                                                                       |
| **Environment**       | Normal operation; User is on the file list view.                                                                                    |
| **Response**          | The system allows the user to drag the file from their operating system and drop it into the browser window to initiate the upload. |
| **Response Measure**  | The interaction is intuitive; upload starts immediately upon drop; no complex navigation required.                                  |

---
