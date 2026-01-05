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
| **Response**          | The attacker attempts to read the file blocks but finds them unintelligible because they are encrypted at rest (in storage) and in transit (HTTPS). |
| **Response Measure**  | 0% data leakage; 100% of stored file blocks are encrypted; Data confidentiality is maintained; No plaintext data is exposed.                        |

### QAS-012: Secure Transmission

| Element                     | Description                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-002                                                                                                                    |
| **Quality Attribute** | Security                                                                                                                  |
| **Source**            | Malicious Actor                                                                                                           |
| **Stimulus**          | An attacker intercepts network traffic between the client and the server (Man-in-the-Middle attack) during a file upload. |
| **Artifact**          | Communication Channel (API/Block Servers)                                                                                 |
| **Environment**       | Public Wi-Fi network.                                                                                                     |
| **Response**          | The system enforces HTTPS/SSL for all data transfers, preventing the attacker from reading or tampering with the data.    |
| **Response Measure**  | Connection is refused if SSL handshake fails; Intercepted data is undecipherable.                                         |

### QAS-013: Access Control

| Element                     | Description                                                                                                     |
| --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | SE-003                                                                                                          |
| **Quality Attribute** | Security                                                                                                        |
| **Source**            | Registered User                                                                                                 |
| **Stimulus**          | User A attempts to access a file that User B has not shared with them.                                          |
| **Artifact**          | Access Control Module                                                                                           |
| **Environment**       | Normal operation.                                                                                               |
| **Response**          | The system verifies the user's permissions against the file's access control list (ACL) and denies the request. |
| **Response Measure**  | Access is denied; User A receives a 403 Forbidden error; The unauthorized access attempt is logged.             |

### QAS-014: Access Revocation

| Element                     | Description                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Scenario ID**       | SE-004                                                                                                       |
| **Quality Attribute** | Security                                                                                                     |
| **Source**            | Registered User                                                                                              |
| **Stimulus**          | User shares a file with a specific recipient (User C) and later revokes that access.                         |
| **Artifact**          | Authorization System                                                                                         |
| **Environment**       | Normal operation.                                                                                            |
| **Response**          | The system updates the permissions immediately. Subsequent attempts by User C to access the file are denied. |
| **Response Measure**  | Access revocation is effective immediately; User C can no longer view or download the file.                  |

---
