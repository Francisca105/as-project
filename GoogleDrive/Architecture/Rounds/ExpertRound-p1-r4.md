# Round 4

## Step 1: Review Inputs

**Purpose of the design round**: The purpose of this round is to address High Availability (HA), Scalability, and Fault Tolerance. We need to ensure the system can handle failures (region, node, network) and scale to support the target user base (10M DAU) and data volume (500PB).

**The primary functional requirements**:
*   **US-1.1: Upload Files** (Ensuring capability remains available under fault conditions)
*   **US-1.2: Download Files** (Ensuring capability remains available under fault conditions)

**The primary quality attribute (QA) scenarios**:
*   **AV-001**: Storage Server Region Outage (P1)
*   **AV-002**: Load Balancer Failure (P1)
*   **AV-003**: Metadata Database Node Failure (P1)
*   **SC-001**: User Base Growth (Horizontal Scaling capability) (P1)
*   **SC-002**: Storage Capacity Expansion (Lifecycle to Glacier) (P1)
*   **PF-002**: Peak Traffic Handling (Preliminary structural support) (P2)

**Any constraints**:
*   **C-7**: Availability and Reliability (Data loss unacceptable) (P1)
*   **C-9**: Scalability and Performance (Horizontal scaling requirement) (P1)

## Step 2: Establish Goal for the Iteration by Selecting Drivers

**Iteration Goal**: The goal of this iteration is to refine the architecture to support high availability and fault tolerance for critical path components (Load Balancers, API Servers, Metadata DB, Storage) and to demonstrate horizontal scalability strategies for handling user and data growth.

**Architectural Drivers to Address**:
*   **AV-001**: Storage Server Region Outage
*   **AV-002**: Load Balancer Failure
*   **AV-003**: Metadata Database Node Failure
*   **SC-001**: User Base Growth
*   **SC-002**: Storage Capacity Expansion
*   **C-7**: Availability and Reliability

## Step 3: Choose One or More Elements of the System to Refine

To implement the required availability and scalability tactics, we must refine the following elements identified in previous rounds:

**Modules**
*   **DataAccessModule**: Needs refinement to support database replication/sharding strategies for HA (AV-003) and Scalability (C-9).
*   **BlockServiceModule**: Needs to support cross-region replication logic or configuration to handle region outages (AV-001).

**Components-and-Connectors**
*   **Load Balancer**: Needs to be explicitly defined as a HA cluster or Multi-AZ setups to handle its own failure (AV-002).
*   **Metadata DB**: Needs to transition from a single logical node to a Cluster/Replicated setup (Primary-Replica) to support HA and Read Scalability (AV-003, SC-001).
*   **Block Server**: Needs to be deployed in an Auto Scaling Group (ASG) pattern (SC-001).
*   **API Server**: Needs to be deployed in an Auto Scaling Group (ASG) pattern (SC-001).
*   **Cloud Storage (S3)**: Needs configuration for Cross-Region Replication (CRR) (AV-001).

## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

For this step, we will use the following patterns and tactics:

**Architectural Tactics**
*   **Availability**:
    *   **Redundancy**: Deploy multiple instances of stateless services (API, Block) across Availability Zones.
    *   **Active-Passive Redundancy**: For the Load Balancer and potentially database writes.
    *   **Active-Active Redundancy**: For stateless services to handle load and failure simultaneously.
    *   **Voting/Quorum**: For database leader election in case of failure.
*   **Scalability**:
    *   **Horizontal Scaling (Scale Out)**: Adding more instances to the ASG for API and Block servers.
    *   **Data Partitioning (Sharding)**: Splitting the metadata database by User ID or Namespace to handle the 10M DAU / 500PB scale (C-9).
    *   **Read Replicas**: Offloading read queries to database replicas.

**Architectural Patterns**
*   **Database Sharding**: Distributing the metadata dataset across multiple database nodes to improve write throughput and manageability.
*   **Leader-Follower Replication**: For database HA and data durability, ensuring ensuring zero data loss (RPO=0) for committed transactions.
*   **Multi-Availability Zone (Multi-AZ) Deployment**: Distributing resources across physically isolated datacenters within a region to protect against localized failures.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

We will refine the following elements:

1.  **Metadata Database Cluster** (Instantiated from Metadata DB)
    *   **Responsibilities**: Store metadata with high availability. Handle leader election. Replicate data for durability.
    *   **Properties**: Replication Latency, Consistency Level.
    *   **Relationships**: API Servers connect to a "Writer Endpoint" (Leader) for writes and "Reader Endpoints" (Replicas) for reads.

2.  **Auto Scaling Groups (API & Block)**
    *   **Responsibilities**: Automatically add/remove EC2 instances based on CPU/Network metrics.
    *   **Properties**: Min size, Max size, Desired capacity.
    *   **Relationships**: Registered with Load Balancer Target Groups.

3.  **Global/Regional Load Balancer**
    *   **Responsibilities**: Route traffic to healthy zones. Failover to secondary region (if active-passive DR is needed, though Multi-AZ is primary focus).

## Step 6: Sketch Views and Record Design Decisions

We will update the views to reflect the HA/Scalability changes.

### Module View Changes
*   **Decomposition View**: Update `DataAccessModule` to show `ShardingLogic` or `ReplicationManager`.

### Component-and-Connector View Changes
*   **Deployment View**: This is where the biggest change happens. We will explicitly show **Availability Zones (AZs)**.
    *   **AZ 1**: Contains LB Node, API Instances, Block Instances, DB Primary.
    *   **AZ 2**: Contains LB Node, API Instances, Block Instances, DB Standby/Replica.
*   **C&C View**: Show the "Database" as a "Database Cluster" with Primary and Replica nodes.

### Design Decisions
*   **Relational Database Sharding**: Decision to shard the database to handle the massive metadata load (Trillions of files).
*   **Active-Passive Database**: Use Multi-AZ RDS for high availability (synchronous replication) to satisfy C-7 (No Data Loss).
*   **Cross-Region S3 Replication**: Enable CRR for S3 buckets to protect against Region Outages (AV-001).

## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose

We have refined the architecture to include Multi-AZ deployments, Auto-Scaling for stateless services, and High Availability configurations for the database and storage.

1.  **Adjustments**: The decision to use synchronous replication for the database is critical for C-7 but introduces a write latency penalty. This is an acceptable trade-off for data integrity.
2.  **Analysis**:
    *   **Availability**: Addressed via Multi-AZ and component redundancy. SPoFs (Single Points of Failure) inside a region are eliminated. Region-wide outage is handled via S3 CRR (data) and potentially multi-region active-passive (compute/DB, though complexity is high).
    *   **Scalability**: Addressed via Horizontal Scaling (ASG) and Sharding.
3.  **New User Stories**: None required at this stage.
4.  **New Quality Scenarios**: None required.
5.  **Next Steps**: Implementation planning or detailed interface specifications.
