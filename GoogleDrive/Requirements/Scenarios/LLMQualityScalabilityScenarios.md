# Quality Attribute Scenarios

## Scalability Scenarios

### QAS-009: User Base Growth

| Element | Description |
|---------|-------------|
| **Scenario ID** | SC-001 |
| **Quality Attribute** | Scalability |
| **Source** | Business Growth |
| **Stimulus** | The number of Daily Active Users (DAU) grows from 10 million to 15 million over a 6-month period. |
| **Artifact** | Metadata Database / API Servers |
| **Environment** | Production environment. |
| **Response** | The system architecture allows for adding more API servers behind the load balancer and sharding the metadata database further without architectural refactoring. |
| **Response Measure** | System capacity increases linearly with added hardware; No downtime required for scaling operations. |

### QAS-010: Storage Capacity Expansion

| Element | Description |
|---------|-------------|
| **Scenario ID** | SC-002 |
| **Quality Attribute** | Scalability |
| **Source** | System Administrator / Automated Monitor |
| **Stimulus** | Total stored data approaches the current allocated capacity (e.g., reaching 80% of 500PB). |
| **Artifact** | Storage System / Cold Storage |
| **Environment** | Normal operation. |
| **Response** | The system automatically moves inactive data (cold data) to cheaper storage (Glacier) and provisions additional S3 buckets/shards for new active data. |
| **Response Measure** | Storage costs are optimized; Write requests never fail due to "disk full" errors. |

---
