# Round 1

## Step 1: Review Inputs

**Purpose of the design round**: Establish the overall system structure, select the reference architecture, and instantiate core components to support basic file operations (Upload/Download) for web and mobile clients.

**The primary functional requirements**:

* **US-1.1: Upload Files**: Users (Registered User) want to upload files to the system so that they can safely store and access them in the cloud.
* **US-1.2: Download Files**: Users want to download their stored files to their local device.

**The primary quality attribute (QA) scenarios**:

* **SC-001 (User Base Growth)**: Scalability scenario where the system scales horizontally by adding more web server instances to handle growth from 10M to 15M DAU.
* **PF-002 (Peak Traffic Handling)**: Performance scenario where the system processes upload requests and metadata updates without degrading latency (Metadata < 200ms) during traffic spikes (480 QPS).

**Any constraints**:

* **C-3: Storage Infrastructure**: Active data must be stored in Amazon S3.
* **C-8: Metadata Persistence**: Metadata must be stored in an ACID-compliant RDBMS.
* **C-4: Supported Platforms**: The system must support Web & Mobile APIs.
* **C-9: Scalability and Performance**: The architecture must support horizontal scaling.

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: Define the high-level system decomposition into major subsystems (Web, API, Storage, Database) to handle file upload/download and layout the foundation for horizontal scalability.

**Architectural Drivers to Address**

* **US-1.1**: Upload Files
* **US-1.2**: Download Files
* **SC-001**: User Base Growth (Horizontal Scaling)
* **C-3**: Storage Infrastructure (S3)
* **C-8**: Metadata Persistence (RDBMS)
* **C-4**: Supported Platforms (Web & Mobile APIs)

## Step 3: Choose One or More Elements of the System to Refine

For this step the software elements to refine will be:

**Modules**

- **System Context**: The entire `Cloud File Storage System` as defined in the context diagram. This is the root element we are decomposing into subsystems/modules.

**Components-and-Connectors**

- **System**: The system boundaries will be populated with runtime components (API Servers, Database, etc.).

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will consider the following design concepts to apply to the software elements to refine:

**Architectural patterns**

- **N-Tier Architecture (Layered)**: To separate presentation (clients), application logic (API servers), and data storage.
- **Control Plane / Data Plane Separation**: Distinct separation between handling file metadata (Control - API Servers) and actual file content (Data - Block Servers/S3).
- **Load Balanced Cluster**: To allow horizontal scaling of the stateless application layer (SC-001).

**Architectural tactics**

- **Scale Out (Horizontal Scaling)**: Adding more instances of API Servers to handle increased load (SC-001).
- **Stateless Services**: Ensuring API servers do not store session state locally, enabling valid load balancing and failover.
- **Defer to External Service**: Using Amazon S3 for file storage (C-3).

**Reference architectures**

- **Cloud-Native Web Application**: Load Balancer -> Stateless API Servers -> Managed Database & Object Storage.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

In this step, we will apply the design concepts identified in Step 4 to the software elements to refine chosen in Step 3 in order to create structures (module, component-and-connector, allocation):

1. **Software Element: Application Layer (API & Block Servers)**

   * **Instantiating elements**:
     * **API Server**: Handles control plane operations (User Auth, Metadata management, Directory structure).
     * **Block Server**: Handles data plane operations (File chunking, Encryption/Decryption, S3 Interaction).
   * **Associating responsibilities**:
     * *API Server*: Authenticate users (C-6), Validate requests, CRUD operations on Metadata DB (C-8), Generate pre-signed URLs or tokens for Block transfers.
     * *Block Server*: Receive file content, split into blocks, compress, encrypt (US-5.1), upload to S3 (C-3).
   * **Designing interfaces**:
     * `POST /api/v1/files/metadata`: Initiate upload (sent to API Server).
     * `PUT /api/v1/files/content`: Upload file blocks (sent to Block Server).
     * `GET /api/v1/files/{file_id}`: Get file metadata and block list.
2. **Software Element: Data Storage Layer**

   * **Instantiating elements**:
     * **Metadata Database**: Relational Database System (PostgreSQL/MySQL).
     * **Object Storage**: Amazon S3 Wrapper/Interface.
   * **Associating responsibilities**:
     * *Metadata DB*: Enforce ACID transactions for file metadata (C-8), maintain consistency (C-5).
     * *Object Storage*: Durable storage of encrypted blocks (C-3).
3. **Software Element: Entry Point**

   * **Instantiating elements**:
     * **Load Balancer**: Nginx / AWS ELB.
   * **Associating responsibilities**:
     * Distribute traffic across API and Block server instances (SC-001).
     * SSL Termination (C-2, SE-002).

## Step 6: Sketch Views and Record Design Decisions

In this step, we will sketch the views and record the decisions, to preserve the results of the previous steps

1. **Module viewtype views**:

   * **View**:
     * **Client Module**: Mobile/Web client logic.
     * **API Service Module**: Handles metadata, auth, user management.
     * **Block Service Module**: Handles file processing (chunking, encryption) and S3 I/O.
     * **Data Access Module**: ORM/DAO layer for Metadata DB.
   * **Decision**: Split backend logic into "Metadata Control" (API Service) and "Data Processing" (Block Service) to allow independent scaling optimization (CPU intensive vs I/O intensive).
2. **Component-and-Connector viewtype views**:

   * **View**:
     * **Clients** (Web/Mobile) connect via HTTPS to **Load Balancer**.
     * **Load Balancer** routes metadata requests to **API Server Cluster**.
     * **Load Balancer** routes file data requests to **Block Server Cluster**.
     * **API Servers** read/write to **Metadata DB** (Primary/Replica).
     * **Block Servers** read/write to **Cloud Storage (S3)**.
   * **Decision**: Use a Load Balancer as the single entry point to abstract the scale-out of backend services.
3. **Allocation viewtype views**:

   * **View**: Deployment Context.
   * **Decision**: Deploy on Cloud Infrastructure (AWS implies use of ELB, S3, RDS).

**Design Decisions Recorded**:

| Decision                                      | Driver         | Rationale                                                                                                                                                                          | Alternatives                                                            |
| :-------------------------------------------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------- |
| **Separation of API and Block Servers** | PF-002, SC-001 | File processing (compression, encryption) is CPU heavy and has different scaling characteristics than metadata operations (I/O heavy). Separating them allows independent scaling. | Monolithic server (simpler but harder to scale specific bottlenecks).   |
| **Use Amazon S3 for File Storage**      | C-3            | Requirement C-3 mandates it. S3 provides off-the-shelf durability and scalability.                                                                                                 | Self-hosted HDFS or Ceph (violations of constraint, high maintenance).  |
| **Use Relational Database (ACID)**      | C-8, C-5       | Requirement C-8 mandates it. Strong consistency (C-5) is easier to guarantee with ACID transactions.                                                                               | NoSQL (Eventual consistency risks US-2.2 conflict handling complexity). |

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

**Analysis of Current Design**:
The proposed architecture successfully establishes the foundational structure required for the Cloud File Storage System.

1. **Functional Coverage**: The separation of `API Servers` and `Block Servers` directly supports the core flows of Uploading (US-1.1) and Downloading (US-1.2). The API server manages the control flow (metadata), while the Block server manages the data flow.
2. **Scalability (SC-001 & C-9)**: The introduction of a Load Balancer and stateless server clusters allows the system to scale horizontally to meet the 10M DAU requirement.
3. **Constraint Satisfaction**:
   * **S3 (C-3)** is integrated as the primary storage.
   * **RDBMS (C-8)** is defined as the metadata store, ensuring ACID compliance.
   * **Security (C-6)** is addressed at the entry point (SSL) and via block encryption responsibilities.

**Review Iteration Goal**:
The goal of defining the high-level decomposition is **Met**. The primary subsystems (Client, LB, API, Block, DB, Storage) are identified and their responsibilities defined.
