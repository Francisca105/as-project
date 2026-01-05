# Quality Attribute Scenarios

## Availability Scenarios

### QAS-001

| Element                     | Description                                                                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-001                                                                                                                                                  |
| **Quality Attribute** | Availability                                                                                                                                             |
| **Source**            | Internal System Component                                                                                                                                |
| **Stimulus**          | A web server or metadata database node crashes or becomes unresponsive.                                                                                  |
| **Artifact**          | System (API Servers, Metadata Database)                                                                                                                  |
| **Environment**       | Normal operation under standard load (10M DAU).                                                                                                          |
| **Response**          | The load balancer detects the failure and redirects traffic to healthy server instances. The database cluster initiates automatic failover to a replica. |
| **Response Measure**  | No service disruption for the user; 99.99% availability is maintained; 0% data loss.                                                                     |

### QAS-002

| Element                     | Description                                                                                                                                   |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-002                                                                                                                                       |
| **Quality Attribute** | Availability                                                                                                                                  |
| **Source**            | External Cloud Provider                                                                                                                       |
| **Stimulus**          | The primary cloud storage region experiences a complete outage.                                                                               |
| **Artifact**          | File Storage System                                                                                                                           |
| **Environment**       | Normal operation.                                                                                                                             |
| **Response**          | The system detects the region unavailability and automatically routes file retrieval and storage requests to the secondary replicated region. |
| **Response Measure**  | Read/Write operations continue to function; failover completes within defined RTO (e.g., < 5 minutes).                                        |

### QAS-003

| Element                     | Description                                                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-003                                                                                                                                                                     |
| **Quality Attribute** | Availability                                                                                                                                                                |
| **Source**            | User / Network Environment                                                                                                                                                  |
| **Stimulus**          | Network connection drops while a user is uploading a 5GB file.                                                                                                              |
| **Artifact**          | Upload Service                                                                                                                                                              |
| **Environment**       | Unstable network connectivity.                                                                                                                                              |
| **Response**          | The system preserves the state of the uploaded chunks. When the connection is restored, the upload resumes from the last successfully received byte rather than restarting. |
| **Response Measure**  | Upload resumes successfully; file integrity is verified; user does not need to re-initiate the process.                                                                     |
