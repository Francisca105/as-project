# Quality Attribute Scenarios

## Scalability Scenarios

### QAS-001

| Element                     | Description                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-001                                                                                                                   |
| **Quality Attribute** | Scalability                                                                                                               |
| **Source**            | User Base Growth                                                                                                          |
| **Stimulus**          | The number of Daily Active Users (DAU) increases to 10 million, generating high concurrent traffic.                       |
| **Artifact**          | System Architecture (Web Servers, Load Balancers)                                                                         |
| **Environment**       | High load operation.                                                                                                      |
| **Response**          | The system scales horizontally by adding more web server instances to the cluster to handle the increased request volume. |
| **Response Measure**  | The system sustains the load without service interruption; Response times remain within acceptable limits.                |

### QAS-002

| Element                     | Description                                                                                                                                   |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-002                                                                                                                                       |
| **Quality Attribute** | Scalability                                                                                                                                   |
| **Source**            | User Uploads                                                                                                                                  |
| **Stimulus**          | The total amount of stored data grows towards 500 Petabytes.                                                                                  |
| **Artifact**          | Metadata Database / Storage System                                                                                                            |
| **Environment**       | Normal operation with accumulating data.                                                                                                      |
| **Response**          | The system employs database sharding to distribute metadata across multiple nodes and utilizes scalable cloud object storage for file blocks. |
| **Response Measure**  | Database queries remain performant; Storage capacity is not exceeded; System continues to accept new files.                                   |

### QAS-003

| Element                     | Description                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-003                                                                                                                    |
| **Quality Attribute** | Scalability                                                                                                                |
| **Source**            | Marketing Campaign / Viral Event                                                                                           |
| **Stimulus**          | A sudden surge in new user sign-ups brings the total user count to 50 million.                                             |
| **Artifact**          | User Management System / Database                                                                                          |
| **Environment**       | Rapid growth phase.                                                                                                        |
| **Response**          | The infrastructure supports the registration and initial storage allocation for the new users without manual intervention. |
| **Response Measure**  | New users can sign up and start using the service immediately; No degradation for existing users.                          |
