# Architectural Constraints

## C-1: Storage Infrastructure
* **Constraint:** The system must use Amazon S3 for active object storage and a cold storage solution (like Amazon S3 Glacier) for inactive data.
* **Context:** The case study explicitly selects Amazon S3 for its industry-leading scalability, availability, security, and performance, including support for cross-region replication.
* **Implication:** The data layer architecture is bound to object storage semantics (buckets, objects) rather than block storage or file system hierarchies.

## C-2: Database Technology
* **Constraint:** The system must use a Relational Database Management System (RDBMS).
* **Context:** The system requires strong consistency and ACID properties to ensure that metadata (users, files, versions) remains consistent across all clients.
* **Implication:** NoSQL solutions are excluded for the primary metadata store. To handle the massive scale (500 PB of data, millions of users), the relational database must be sharded.

## C-3: Consistency Model
* **Constraint:** The system must enforce Strong Consistency.
* **Context:** It is explicitly stated that it is unacceptable for a file to be shown differently by different clients at the same time.
* **Implication:** The architecture must ensure that cache replicas and the master database are consistent, requiring cache invalidation on database writes.

## C-4: Communication Protocols
* **Constraint:** The Notification Service must use Long Polling rather than WebSockets.
* **Context:** Communication is uni-directional (server to client) and notifications are infrequent with no bursts of data, making Long Polling a more suitable choice than persistent bi-directional WebSocket connections.
* **Implication:** The client-side and server-side networking logic must be designed to handle connection timeouts and immediate re-connection cycles typical of long polling.

## C-5: Security Standards
* **Constraint:** All file data must be encrypted at rest and in transit.
* **Context:** Security requirements mandate that files in storage be encrypted and all network transmission occur over HTTPS/SSL.
* **Implication:** Block servers must implement encryption logic before writing to S3, and decryption logic upon retrieval. SSL termination must be handled at the load balancer or API server level.

## C-6: File Size Limit
* **Constraint:** The system must enforce a maximum file size of 10 GB.
* **Context:** This is a hard limit defined in the design scope.
* **Implication:** The upload service must validate file sizes and reject files exceeding this limit. It also emphasizes the need for resumable uploads for large files within this range.
