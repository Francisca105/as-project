# Quality Attributes / Non-Functional Requirements

## Quality Attributes

### QA-1: Availability
- Description: The system must ensure high availability to support 10 million daily active users. Users should be able to access, upload, and download files even if individual servers or components fail. The architecture must support failover and redundancy (e.g., cross-region replication) to prevent service disruptions and ensure data durability, as data loss is unacceptable.

### QA-2: Performance
- Description: The system must provide fast synchronization speeds to ensure a seamless user experience across devices. It must efficiently manage network bandwidth (e.g., using delta sync) to accommodate users on mobile data plans. Additionally, the system must be scalable to handle high volumes of traffic (peak QPS ~480) and storage requirements (500 PB total) without significant degradation in response time.

### QA-3: Security
- Description: The system must guarantee the confidentiality and integrity of user data. All files must be encrypted at rest within the storage system and during transmission over the network (HTTPS). Access control mechanisms must be in place to ensure that only authorized users can access or share specific files.

### QA-4: Usability
- Description: The system must be easy to use across web and mobile platforms, supporting intuitive interactions like drag-and-drop for uploads. It must also provide clear feedback on system status (e.g., upload progress) and effectively assist users in resolving synchronization conflicts when concurrent updates occur.

### QA-5: Scalability
- Description: The system must handle high volumes of traffic, specifically supporting 10 million Daily Active Users and 50 million total signed-up users. It must scale horizontally by adding web servers and employing database sharding to manage 500 Petabytes of allocated space.