# Round 1 Design Execution

## Step 1: Review Inputs

**Purpose of the design round**: Establish the overall system structure, select the reference architecture, and instantiate core components to support basic file operations (Upload/Download) for web and mobile clients. Backtracking or Re-Starting is not applicable as we are essentially confirming the start of the design.

**The primary functional requirements**:
- US-1.1: Upload Files
- US-1.2: Download Files

**The primary quality attribute (QA) scenarios**:
- SC-001: User Base Growth (Horizontal Scaling capability)
- PF-002: Peak Traffic Handling (Preliminary structural support)

**Any constraints**:
- C-3: Storage Infrastructure (Active data in S3)
- C-8: Metadata Persistence (RDBMS)
- C-4: Supported Platforms (Web & Mobile APIs)
- C-9: Scalability and Performance (Horizontal scaling requirement)

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: Select the reference architecture and decompose the system into high-level modules to handle file uploads/downloads and metadata management, ensuring horizontal scalability.

**Architectural Drivers to Address**:
- US-1.1 (Upload)
- US-1.2 (Download)
- C-3 (S3 Storage)
- C-8 (RDBMS Metadata)
- SC-001 (Scalability)

## Step 3: Choose One or More Elements of the System to Refine

**Modules**:
- System (The entire "Cloud File Storage System" context)

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

**Reference Architectures**:
- **Microservices Architecture**: Chosen to satisfy the scalability (SC-001) and independent deployment requirements. It allows us to scale the "Block Service" (heavy I/O) independently from the "Metadata Service" (transactional).
- **Three-Tier Architecture (Logical)**: Presentation (Clients), Application Logic (Services), Data (DB/Object Storage).

**Architectural Patterns**:
- **API Gateway**: To provide a single entry point for Web and Mobile clients (C-4) and handle routing/auth.
- **Database-per-Service**: To decouple metadata management from other concerns (though for this round, we focus on the core metadata service).

**Design Decisions**:
1.  **Split Control and Data Plane**: Separate the flow of file content (Data) from file attributes (Metadata). This is critical for performance (PF-002) because file content handles GBs of data, while metadata handles KBs.
2.  **Use S3 for Blob Storage**: Direct satisfaction of C-3.
3.  **Use RDBMS for Metadata**: Direct satisfaction of C-8, ensuring ACID properties for file structure.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

1.  **API Gateway**:
    *   *Responsibilities*: Routing, Authentication (Preliminary), Rate Limiting.
    *   *Interface*: REST/HTTP.

2.  **Metadata Service**:
    *   *Responsibilities*: Manage user file directory structure, file versions, and mappings to S3 objects.
    *   *Data Store*: RDBMS (e.g., PostgreSQL/MySQL).

3.  **Block Service**:
    *   *Responsibilities*: Handle the upload of file chunks, interact with S3.
    *   *Data Store*: S3.

4.  **Clients (Web/Mobile)**:
    *   *Responsibilities*: Chunck files, encrypt (to be refined in Round 3, but placeholder now), call APIs.

## Step 6: Sketch Views and Record Design Decisions

**(See updated LLMArchitecture-p1-r0.md for the diagrams)**

**Decisions Recorded**:
- Selected Microservices style for scalability.
- Separated Block Service from Metadata Service.
- Adopted S3 for storage and RDBMS for metadata.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal

- **US-1.1/1.2**: Addressed by Block Service + Metadata Service APIs.
- **C-3**: Addressed by Block Service using S3 library.
- **C-8**: Addressed by Metadata Service using RDBMS.
- **SC-001**: Addressed by allowing Metadata and Block services to scale independently behind the Load Balancer/Gateway.

The goal for Round 1 is achieved. The skeleton is ready for the synchronization logic in Round 2.
