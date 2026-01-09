# Round 4: High Availability, Scalability, and Fault Tolerance

## Step 1: Review Inputs

### Design Purpose
The purpose of this round is to refine the architecture to ensure **High Availability (HA)**, **Scalability**, and **Fault Tolerance**. We will focus on designing tactics to handle specific failure modes (e.g., region outages, database failures) and ensuring the system can handle the target load (10M DAU) reliably.

### Primary Drivers

**User Stories:**
*   **US-1.1:** Upload Files (Ensuring availability under fault conditions)
*   **US-1.2:** Download Files (Ensuring availability under fault conditions)

**Quality Attribute Scenarios:**
*   **AV-001 (Storage Server Region Outage):** Complete outage in one storage region; failover to replica with 0% data loss. (P1)
*   **AV-002 (Load Balancer Failure):** Primary LB stops responding; secondary takes over in < 5s. (P1)
*   **AV-003 (Metadata Database Node Failure):** Node crash; failover to replica with 0% data loss. (P1)
*   **SC-001 (User Base Growth):** Scale horizontally (web servers) to support growth from 10M to 15M DAU. (P1)
*   **SC-002 (Storage Capacity Expansion):** Auto-move inactive data to cold storage when approaching capacity (500PB). (P1)
*   **PF-002 (Peak Traffic Handling):** Handle 480 QPS (10M DAU) without latency degradation. (P2)

**Constraints:**
*   **C-7:** Availability and Reliability (Data loss is unacceptable). (P1)
*   **C-9:** Scalability (Must scale to 10M DAU). (P1)

### Current Architecture Status
The current architecture (Result of Round 3) has established:
*   **Module Structure:** Decomposition into Client, API, Block, Notification, and Data Access modules.
*   **Core Mechanics:** Delta sync, chunking/hashing, and long-polling for notifications.
*   **Security:** Envelope encryption with KMS and simple ACL-based sharing.
*   **Deployment:** Distinction between API and Block server fleets, but the deployment view currently lacks explicit redundancy details (e.g., Availability Zones, Failover mechanisms).

### Backlog
The following items from the Design Plan must be addressed in this round:
1.  Refine **Database Deployment** for High Availability (Master-Slave/Multi-AZ).
2.  Refine **Load Balancer** configuration for redundancy.
3.  Refine **Storage (S3)** configuration for Cross-Region Replication (CRR).
4.  Formalize **Auto-Scaling** policies for stateless services (API/Block servers).

## Step 2: Establish Iteration Goal by Selecting Drivers

### Iteration Goal
The goal of this iteration is to design the **redundancy and failover mechanisms** for the critical system components (Database, Load Balancer, Storage, and Compute) to satisfy the High Availability (HA) and Scalability requirements. We will specifically focus on preventing single points of failure (SPoF) and ensuring 0% data loss.

### Selected Drivers for this Iteration

*   **AV-001 (Storage Server Region Outage):** Requires Cross-Region Replication (CRR) for S3.
*   **AV-002 (Load Balancer Failure):** Requires redundant Load Balancers (Active-Passive or Active-Active with DNS Failover).
*   **AV-003 (Metadata Database Node Failure):** Requires Master-Slave replication with automatic failover (Multi-AZ).
*   **SC-001 (User Base Growth):** Requires Auto-Scaling Groups (ASG) for API and Block servers.
*   **C-7 (Reliability - No Data Loss):** Underpins the need for synchronous replication where possible (DB) and highly durable storage (S3).

## Step 3: Choose One or More Elements of the System to Refine

To satisfy the HA and Scalability drivers, we must refine the deployment configuration of the following elements:

1.  **Metadata Database:** Currently defined as a single logical "RDBMS". It must be refined into a replicated cluster.
2.  **Load Balancer:** Currently a single logical component. It must be refined into a redundant setup.
3.  **Cloud Storage (S3):** Currently a single storage bucket logic. It must be refined to support multi-region resilience.
4.  **Server Fleets (API & Block):** Currently defined as "Clusters". We must explicitly define the auto-scaling and availability zone distribution logic.

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

We select the following design concepts (Tactics & Patterns) to address the drivers:

| Driver | Element | Selected Design Concept | Rationale |
| :--- | :--- | :--- | :--- |
| **AV-003** (DB Failure) | **Metadata Database** | **Active-Passive Replication (Multi-AZ)** | **Multi-AZ Deployment** (e.g., AWS RDS Multi-AZ) provides synchronous replication to a standby instance in a different Availability Zone. If the primary fails, automatic failover occurs with zero data loss (RPO=0) for committed transactions. |
| **AV-002** (LB Failure) | **Load Balancer** | **DNS Failover & Global Server Load Balancing (GSLB)** | Using a DNS service (e.g., Route 53) with health checks to route traffic. If a regional endpoint or LB fails, DNS updates to point to a healthy backup. |
| **AV-001** (Region Outage) | **Cloud Storage** | **Cross-Region Replication (CRR)** | Asynchronously replicates objects from a source bucket in one region to a destination bucket in another region. Ensures data survives a total regional catastrophe. |
| **SC-001** (Growth) | **Server Fleets** | **Auto Scaling Groups (ASG) & Statelessness** | **Stateless Services** (API/Block servers) allow any request to be handled by any instance. **ASG** automatically adds/removes instances based on CPU/Request count metrics. |
| **C-7** (Reliability) | **System-Wide** | **Availability Zones (AZ) Bundling** | Distributing all redundant components (Web Servers, DB Standby) across physically separate data centers (AZs) within a region to protect against localized failures (fire, power, flood). |

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### Instantiate Elements
To support the selected concepts, we instantiate the following physical/infrastructure elements:

1.  **Database Cluster (Multi-AZ):**
    *   `DB_Primary`: Handles all Write operations and Strong Consistency Reads. Located in **AZ-1**.
    *   `DB_Standby`: Synchronous replica. Passive (no traffic) unless failover occurs. Located in **AZ-2**.
    *   `DB_Proxy` (Optional but good practice): Manages connection pooling and faster failover routing.

2.  **Server Fleets (Auto Scaling):**
    *   `API_ASG`: Auto Scaling Group for API Servers. Configured to maintain min/max instances (e.g., Min: 4, Max: 100). spans **AZ-1 & AZ-2**.
    *   `Block_ASG`: Auto Scaling Group for Block Servers. Spans **AZ-1 & AZ-2**.

3.  **Load Balancing:**
    *   `Public_ALB`: Application Load Balancer listening on HTTP/HTTPS. Distributed across **AZ-1 & AZ-2** subnets.
    *   `DNS_Service` (e.g., Route 53): Configured with Health Checks pointing to the ALB.

4.  **Storage Replication:**
    *   `S3_Primary_Bucket`: In Region A (e.g., us-east-1).
    *   `S3_Backup_Bucket`: In Region B (e.g., us-west-2).
    *   `Replication_Rule`: Configured on Primary Bucket to replicate objects with specific tags/prefixes to Backup Bucket.

### Allocate Responsibilities
| Element | Responsibility |
| :--- | :--- |
| **Cloud Provider (Structure)** | **Detection & Replacement**: Detecting failed EC2 instances and replacing them via ASG. Detecting DB Primary failure and promoting Standby (DNS/IP swap). |
| **API/Block Servers** | **Stateless Processing**: Must not store any session state locally. Session state (if any) is offloaded to the DB or Redis (which also needs Multi-AZ, though not explicitly detailed here). |
| **DNS Service** | **Traffic Routing**: Resolving the domain name to the healthy Load Balancer IP addresses. |

### Define Interfaces
*   **Database Interface:** The application refers to the database via a logical DNS name (e.g., `db-cluster.internal`) rather than a specific IP. This DNS name allows the Cloud Provider to swap the underlying IP during failover without code changes associated with the implementation of AV-003.

## Step 6: Sketch Views and Record Design Decisions

### Deployment View (Refined)
The deployment view must now explicitly show the **Region** and **Availability Zone** boundaries.

*   **Region:** The geographic boundary.
*   **Availability Zones (AZ-1, AZ-2):** Isolate failure domains.
*   **Subnets:** Public (LB) vs Private (App/DB).

*(See Architecture Document Section 6 for the detailed diagram)*

### Design Decisions
1.  **Decision:** Use **Synchronous Replication** for Metadata DB.
    *   **Rationale:** C-7 (No Data Loss) and C-5 (Strong Consistency) mandate that a write confirmed to the user must be durable. Async replication risks losing the last few milliseconds of data during a crash.
2.  **Decision:** Use **Asynchronous replication** (CRR) for S3 File Content.
    *   **Rationale:** Synchronous replication over WAN (Cross-Region) introduces too much latency for file uploads (PF-002). S3 provides very high durability (11 9s) within a region. CRR is for *disaster recovery* (Region Wipeout), where RPO > 0 is acceptable compared to the latency cost of RPO=0 across regions.
3.  **Decision:** **Active-Passive** Database strategy.
    *   **Rationale:** Simpler to implement than Active-Active (Multi-Master) and sufficient for the read/write split (1:1) at this scale, provided caching is effective.

## Step 7: Perform Analysis of Current Design and Review Iteration Goal

### Analysis
| Driver | Status | Analysis |
| :--- | :--- | :--- |
| **AV-001** (Region Outage) | **Satisfied** | S3 CRR ensures file data exists in Region B. DB snapshots/Read Replicas (if added) in Region B ensure metadata survival. |
| **AV-002** (LB Failure) | **Satisfied** | ALB is inherently highly available. DNS Failover adds another layer. |
| **AV-003** (DB Failure) | **Satisfied** | Multi-AZ RDS handles this automatically with < 60s downtime and 0 data loss. |
| **SC-001** (Growth) | **Satisfied** | ASG allows adding servers dynamically. We just need to ensure the DB doesn't become the bottleneck (addressed by caching in R3 and Sharding in R1). |

### Conclusion
The architecture now possesses the necessary structural elements to withstand major component failures and scale dynamically. The iteration goal is achieved.
