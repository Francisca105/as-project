# Quality Attribute Scenarios

## Scalability Scenarios

### QAS-001:

| Element               | Description                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| **Scenario ID**       | QAS-001                                                                                          |
| **Quality Attribute** | Scalability                                                                                      |
| **Source**            | System Load Balancer                                                                             |
| **Stimulus**          | A sudden spike of 200,000 concurrent users uploading files.                                      |
| **Artifact**          | API server cluster                                                                               |
| **Environment**       | Peak traffic conditions                                                                          |
| **Response**          | Load balancer auto-scales API servers horizontally to handle the increased request volume.       |
| **Response Measure**  | Successful scaling with < 2% request failure rate; throughput maintained within 90% of baseline. |

---

### QAS-002:

| Element               | Description                                                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-002                                                                                                  |
| **Quality Attribute** | Scalability                                                                                              |
| **Source**            | End User Population Growth                                                                               |
| **Stimulus**          | System grows from 10M to 25M daily active users.                                                         |
| **Artifact**          | Metadata database cluster                                                                                |
| **Environment**       | Long-term operational scaling                                                                            |
| **Response**          | Metadata DB shards are increased, and read replicas added; caching layer absorbs increased read traffic. |
| **Response Measure**  | 95th percentile metadata queries remain < 200 ms; DB utilization < 70%.                                  |

---

### QAS-003:

| Element               | Description                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| **Scenario ID**       | QAS-003                                                                                          |
| **Quality Attribute** | Scalability                                                                                      |
| **Source**            | Cloud Storage System                                                                             |
| **Stimulus**          | Storage consumption increases by 10 petabytes due to user file growth.                           |
| **Artifact**          | Cloud object storage and replication layers                                                      |
| **Environment**       | Continuous growth of stored data                                                                 |
| **Response**          | Cloud storage automatically provisions additional capacity and maintains replication guarantees. |
| **Response Measure**  | Zero manual intervention; replication SLA maintained at 99.999999999% durability.                |

---

### QAS-004:

| Element               | Description                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-004                                                                                     |
| **Quality Attribute** | Scalability                                                                                 |
| **Source**            | Notification Service                                                                        |
| **Stimulus**          | A large shared folder triggers thousands of update notifications simultaneously.            |
| **Artifact**          | Notification service cluster                                                                |
| **Environment**       | Bursty event loads                                                                          |
| **Response**          | Notification service scales horizontally to handle long-poll connections and event fan-out. |
| **Response Measure**  | Notification latency remains < 1.5 seconds during spikes.                                   |

---

### QAS-005:

| Element               | Description                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Scenario ID**       | QAS-005                                                                                     |
| **Quality Attribute** | Scalability                                                                                 |
| **Source**            | Multi-Device User Base                                                                      |
| **Stimulus**          | A sync event triggers simultaneous downloads across 5 million devices.                      |
| **Artifact**          | Block servers, CDN layer                                                                    |
| **Environment**       | Global sync fan-out event                                                                   |
| **Response**          | CDN offloads the majority of block downloads; block servers scale to meet remaining demand. |
| **Response Measure**  | Download throughput degradation < 10%; no more than 0.2% of requests time out.              |

---
