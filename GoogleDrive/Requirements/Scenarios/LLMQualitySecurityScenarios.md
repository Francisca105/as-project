# Quality Attribute Scenarios

## Security Scenarios

### QAS-001:

| Element               | Description                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-001                                                                                        |
| **Quality Attribute** | Security                                                                                       |
| **Source**            | Malicious Actor                                                                                |
| **Stimulus**          | Attempts to intercept file upload or download traffic.                                         |
| **Artifact**          | Client-to-server communication channel                                                         |
| **Environment**       | Network under potential man-in-the-middle attack                                               |
| **Response**          | System enforces strict TLS encryption; connection is rejected if certificate validation fails. |
| **Response Measure**  | 100% of insecure or tampered connections are blocked.                                          |

---

### QAS-002:

| Element               | Description                                                          |
| --------------------- | -------------------------------------------------------------------- |
| **Scenario ID**       | QAS-002                                                              |
| **Quality Attribute** | Security                                                             |
| **Source**            | Unauthorized User                                                    |
| **Stimulus**          | Attempts to access a private file URL without permission.            |
| **Artifact**          | Access control and authorization subsystem                           |
| **Environment**       | Normal system operation                                              |
| **Response**          | System rejects the request and logs the attempt for audit.           |
| **Response Measure**  | Zero unauthorized accesses; audit log entry created within < 200 ms. |

---

### QAS-003:

| Element               | Description                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-003                                                                      |
| **Quality Attribute** | Security                                                                     |
| **Source**            | Compromised Device                                                           |
| **Stimulus**          | Device attempts to send malformed or tampered block data to upload pipeline. |
| **Artifact**          | Block server validation logic                                                |
| **Environment**       | File upload with modified or corrupted data blocks                           |
| **Response**          | System rejects corrupted blocks, halts upload, and alerts the user.          |
| **Response Measure**  | Detection of 100% malformed blocks; user notified within < 1 second.         |

---

### QAS-004:

| Element               | Description                                                                      |
| --------------------- | -------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-004                                                                          |
| **Quality Attribute** | Security                                                                         |
| **Source**            | Malicious Insider                                                                |
| **Stimulus**          | Attempts to read encrypted file blocks directly from cloud storage.              |
| **Artifact**          | Encrypted block storage                                                          |
| **Environment**       | Storage-level read attempt without access to keys                                |
| **Response**          | Data remains unreadable due to strong encryption; unauthorized access is logged. |
| **Response Measure**  | Zero decrypted blocks exposed; audit event generated within < 300 ms.            |

---

### QAS-005:

| Element               | Description                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-005                                                                                     |
| **Quality Attribute** | Security                                                                                    |
| **Source**            | End User                                                                                    |
| **Stimulus**          | User shares a file with edit permissions to a collaborator.                                 |
| **Artifact**          | File sharing and permissions subsystem                                                      |
| **Environment**       | Normal collaborative usage                                                                  |
| **Response**          | System enforces permission boundaries; collaborator receives only the granted access level. |
| **Response Measure**  | 0 unauthorized actions by collaborator; permission application completes within < 500 ms.   |

---
