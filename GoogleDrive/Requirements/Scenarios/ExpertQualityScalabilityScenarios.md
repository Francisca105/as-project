# Quality Attribute Scenarios

## Scalability Scenarios

### QAS-008: User Base Growth

| Element                     | Description                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SC-001                                                                                                                                |
| **Quality Attribute** | Scalability                                                                                                                           |
| **Source**            | User Base Growth                                                                                                                      |
| **Stimulus**          | The number of Daily Active Users (DAU) grows from 10 million to 15 million over a 6-month period, generating high concurrent traffic. |
| **Artifact**          | Metadata Database / API Servers (Web Servers, Load Balancers)                                                                        |
| **Environment**       | Production environment.                                                                                                               |
| **Response**          | The system scales horizontally by adding more web server instances to the cluster to handle the increased request volume.             |
| **Response Measure**  | The system sustains the load without service interruption; Response times remain within acceptable limits.                            |

### QAS-009: Storage Capacity Expansion

| Element                     | Description                                                                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SC-002                                                                                                                                                     |
| **Quality Attribute** | Scalability                                                                                                                                                |
| **Source**            | System Administrator / Automated Monitor                                                                                                                   |
| **Stimulus**          | Total stored data approaches the current allocated capacity (e.g., reaching 80% of 500PB).                                                                 |
| **Artifact**          | Storage System / Cold Storage                                                                                                                              |
| **Environment**       | Normal operation with accumulating data.                                                                                                                  |
| **Response**          | The system automatically moves inactive data (cold data) to cheaper storage (Glacier) and provisions additional S3 buckets/shards for new active data.     |
| **Response Measure**  | Storage costs are optimized; Write requests never fail due to "disk full" errors; Storage capacity is not exceeded; System continues to accept new files. |

### QAS-010: New User Registration

| Element                     | Description                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SC-003                                                                                                                     |
| **Quality Attribute** | Scalability                                                                                                                |
| **Source**            | Marketing Campaign / Viral Event                                                                                           |
| **Stimulus**          | A sudden surge in new user sign-ups brings the total user count to 50 million.                                             |
| **Artifact**          | User Management System / Database                                                                                          |
| **Environment**       | Rapid growth phase.                                                                                                        |
| **Response**          | The infrastructure supports the registration and initial storage allocation for the new users without manual intervention. |
| **Response Measure**  | New users can sign up and start using the service immediately; No degradation for existing users.                          |

---
