# Quality Attribute Scenarios

## Security Scenarios

### QAS-011: Data Encryption at Rest

| Element                     | Description                                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-001                                                                                                                                              |
| **Quality Attribute** | Security                                                                                                                                            |
| **Source**            | Malicious Actor (Internal or External)                                                                                                              |
| **Stimulus**          | An attacker gains physical or root access to the underlying cloud storage buckets.                                                                  |
| **Artifact**          | Storage System / Network Channel                                                                                                                    |
| **Environment**       | Normal operation; potentially compromised infrastructure.                                                                                           |
| **Response**          | Stored data remains confidential and is not exposed in plaintext. |
| **Response Measure**  | 0% data leakage; 100% of stored file blocks remain protected; Data confidentiality is maintained; No plaintext data is exposed.                        |

### QAS-012: Secure Transmission

| Element                     | Description                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-002                                                                                                                    |
| **Quality Attribute** | Security                                                                                                                  |
| **Source**            | Malicious Actor                                                                                                           |
| **Stimulus**          | An attacker intercepts network traffic between the client and the server (Man-in-the-Middle attack) during a file upload. |
| **Artifact**          | Communication Channel (API/Block Servers)                                                                                 |
| **Environment**       | Public Wi-Fi network.                                                                                                     |
| **Response**          | Intercepted network traffic does not reveal usable plaintext data to an attacker.    |
| **Response Measure**  | Connection is refused if secure channel negotiation fails; Intercepted data is not recoverable.                                         |

### QAS-013: Access Control

| Element                     | Description                                                                                                     |
| --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-003                                                                                                          |
| **Quality Attribute** | Security                                                                                                        |
| **Source**            | Registered User                                                                                                 |
| **Stimulus**          | User A attempts to access a file that User B has not shared with them.                                          |
| **Artifact**          | Access Control Module                                                                                           |
| **Environment**       | Normal operation.                                                                                               |
| **Response**          | The access request is denied and the user is informed of insufficient permissions. |
| **Response Measure**  | Access is denied; The unauthorized access attempt is logged.             |

### QAS-014: Access Revocation

| Element                     | Description                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Scenario ID**       | SE-004                                                                                                       |
| **Quality Attribute** | Security                                                                                                     |
| **Source**            | Registered User                                                                                              |
| **Stimulus**          | User shares a file with a specific recipient (User C) and later revokes that access.                         |
| **Artifact**          | Authorization System                                                                                         |
| **Environment**       | Normal operation.                                                                                            |
| **Response**          | Revoked access no longer permits the former recipient to access the file. |
| **Response Measure**  | Access revocation is effective immediately; The former recipient can no longer view or download the file.                  |

---
