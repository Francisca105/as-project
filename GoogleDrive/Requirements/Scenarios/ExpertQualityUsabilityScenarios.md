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
| **Response**          | The user is presented with clear options to resolve the conflict without data loss.                                                                                                          |
| **Response Measure**  | User is notified of the conflict immediately upon sync attempt; User can resolve the conflict without data loss or confusion; Resolution options are clearly presented. |

### QAS-016: Upload Progress Feedback

| Element                     | Description                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-002                                                                                                                                |
| **Quality Attribute** | Usability                                                                                                                             |
| **Source**            | Registered User                                                                                                                       |
| **Stimulus**          | User initiates a large file upload (e.g., 5GB).                                                                                      |
| **Artifact**          | Web Interface / Client App                                                                                                            |
| **Environment**       | Upload in progress.                                                                                                                   |
| **Response**          | The user sees real-time progress feedback and receives confirmation when the upload completes.                             |
| **Response Measure**  | User is informed of system status; User knows the application is working and receives confirmation upon completion. |

### QAS-017: File List Navigation

| Element                     | Description                                                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | US-003                                                                                                                              |
| **Quality Attribute** | Usability                                                                                                                           |
| **Source**            | Registered User                                                                                                                     |
| **Stimulus**          | User wants to upload a file from their desktop to the web application.                                                              |
| **Artifact**          | Web Interface                                                                                                                       |
| **Environment**       | Normal operation; User is on the file list view.                                                                                    |
| **Response**          | The system provides an intuitive, minimal-step way for the user to start an upload. |
| **Response Measure**  | The interaction is intuitive; upload starts with minimal steps; no complex navigation required.                                  |

---
