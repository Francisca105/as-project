# Quality Attribute Scenarios

## Security Scenarios

### QAS-001

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-001 |
| **Quality Attribute** | Security |
| **Source** | Malicious Actor / Unauthorized User |
| **Stimulus** | An attacker gains physical access to the storage servers or intercepts network traffic during file upload. |
| **Artifact** | Storage System / Network Channel |
| **Environment** | Normal operation; potentially compromised infrastructure. |
| **Response** | The system ensures data is encrypted at rest (in storage) and in transit (HTTPS). The attacker sees only encrypted, unintelligible data. |
| **Response Measure** | 0% data leakage; Confidentiality is maintained. |

### QAS-002

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-002 |
| **Quality Attribute** | Security |
| **Source** | Registered User |
| **Stimulus** | User A attempts to access a file that User B has not shared with them. |
| **Artifact** | Access Control Module |
| **Environment** | Normal operation. |
| **Response** | The system verifies the user's permissions against the file's access control list (ACL) and denies the request. |
| **Response Measure** | Access is denied; User A receives a 403 Forbidden error; The unauthorized access attempt is logged. |

### QAS-003

| Element | Description |
|---------|-------------|
| **Scenario ID** | QAS-003 |
| **Quality Attribute** | Security |
| **Source** | Registered User |
| **Stimulus** | User shares a file with a specific recipient (User C) and later revokes that access. |
| **Artifact** | Authorization System |
| **Environment** | Normal operation. |
| **Response** | The system updates the permissions immediately. Subsequent attempts by User C to access the file are denied. |
| **Response Measure** | Access revocation is effective immediately; User C can no longer view or download the file. |
