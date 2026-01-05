# Quality Attribute Scenarios

## Security Scenarios

### QAS-005: Data Encryption at Rest

| Element | Description |
|---------|-------------|
| **Scenario ID** | SE-001 |
| **Quality Attribute** | Security |
| **Source** | Malicious Actor (Internal or External) |
| **Stimulus** | An attacker gains physical or root access to the underlying cloud storage buckets. |
| **Artifact** | Stored File Blocks |
| **Environment** | Compromised storage infrastructure. |
| **Response** | The attacker attempts to read the file blocks but finds them unintelligible because they are encrypted. |
| **Response Measure** | 100% of stored file blocks are encrypted; Data confidentiality is maintained; No plaintext data is exposed. |

### QAS-006: Secure Transmission

| Element | Description |
|---------|-------------|
| **Scenario ID** | SE-002 |
| **Quality Attribute** | Security |
| **Source** | Malicious Actor |
| **Stimulus** | An attacker intercepts network traffic between the client and the server (Man-in-the-Middle attack) during a file upload. |
| **Artifact** | Communication Channel (API/Block Servers) |
| **Environment** | Public Wi-Fi network. |
| **Response** | The system enforces HTTPS/SSL for all data transfers, preventing the attacker from reading or tampering with the data. |
| **Response Measure** | Connection is refused if SSL handshake fails; Intercepted data is undecipherable. |

---
