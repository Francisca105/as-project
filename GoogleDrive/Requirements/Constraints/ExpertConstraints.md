# Architectural Constraints

## C-1: File Size Limit
* ```Individual``` file uploads must not exceed 10 GB.
* The system must strictly enforce this limit for all upload mechanisms.
```
* Upload services must validate file size before and during upload, supporting resumable uploads for large files within this limit.
```

```Temos de mencionar o espaço total que o client tem para o total de ficheiros?```

## C-x: Communication Standards
* All file data must be encrypted in transit and at rest.

```
Implication:
Encryption and decryption logic must be handled by backend components (e.g., block servers), and SSL termination must be supported by load balancers or API servers.
```

## C-2: Storage Infrastructure
* The system must use cloud object storage for file persistence.
* Active data must be stored in Amazon S3, with support for cross-region replication.
* Inactive data must be moved to cold storage (e.g., Amazon S3 Glacier).

Implication:
The architecture is constrained to object storage semantics (buckets, objects) and must support lifecycle policies for data migration.

## C-3: Supported Platforms and Clients
* The system must support both web and mobile clients (browser, smartphone, tablet).
* Backend services must provide APIs compatible with all supported platforms.
* The system must support any file type.

## C-4: Consistency Model
* The system must enforce strong consistency by default.
* It is unacceptable for a file to be shown differently by different clients at the same time.

Implication:
Cache replicas and the master data store must be kept consistent, requiring cache invalidation on writes and careful coordination between storage and metadata services.no

## C-5: Security
* All APIs require user authentication.
* All client–server communication must use HTTPS with SSL/TLS.


## C-6: Availability and Reliability
* Data loss is unacceptable.
* The system must guarantee the durability of stored files and its replication across multiple locations.
* The system must remain available despite partial failures (servers, storage, or network components).

Implication:
The architecture must avoid single points of failure and support failover mechanisms at all critical layers.

```
## C-7: Metadata Persistence
* Metadata must be stored in an ACID-compliant Relational Database Management System (RDBMS).
* The relational database must support replication and sharding to handle scale.

Implication:
NoSQL databases are excluded as the primary metadata store due to consistency requirements.
```

## C-8: Scalability and Performance
* The system must scale to at least 50 million registered users and 10 million daily active users.
* The architecture must support horizontal scaling of API servers, storage, and supporting services.
* File synchronization must be optimized for fast sync speed and efficient bandwidth usage.

## C-9: Synchronization and Conflict Management
* The system must support resumable uploads for large files.
* Only modified file blocks may be transferred during updates (delta sync).
* Concurrent file updates must follow a first-write-wins strategy, with explicit conflict detection and resolution for later updates.

## C-10: Notification and Offline Support
* Clients must be notified of file changes using a server-driven notification mechanism.
* The notification service must use long polling, not WebSockets.
* The system must support offline clients and synchronize changes when connectivity is restored.

Implication:
Client and server implementations must handle long-lived connections, reconnections, and delayed synchronization safely.