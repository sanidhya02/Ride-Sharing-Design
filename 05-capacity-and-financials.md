# 5. Capacity Planning & Financial Modeling

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

## 5.1 AWS Resource Sizing (Per Region — 3 Active Regions)

### ElastiCache Redis — Geospatial Cluster

| Parameter | Value |
|---|---|
| Node type | cache.r6g.2xlarge (8 vCPU, 52.5 GB) |
| Shards per region | 7 (20 globally / 3 regions) |
| Replicas per shard | 1 (Multi-AZ failover) |
| Total nodes per region | 14 (7 primary + 7 replica) |
| Write throughput per shard | ~100K ops/sec |
| Total write capacity per region | ~700K ops/sec |
| Memory per shard | ~52 GB (500K drivers × ~100 bytes = 50 MB, massive headroom) |
| Monthly cost per region | ~$3,200 (14 nodes × $228/node) |

### ElastiCache Redis — Lock Cluster

| Parameter | Value |
|---|---|
| Node type | cache.r6g.large (2 vCPU, 13.07 GB) |
| Shards per region | 3 |
| Replicas per shard | 1 |
| Total nodes per region | 6 |
| Lock throughput per shard | ~150K ops/sec |
| Total lock capacity per region | ~450K ops/sec |
| Monthly cost per region | ~$840 (6 nodes × $140/node) |

### Amazon MSK (Kafka)

| Parameter | Value |
|---|---|
| Broker type | kafka.m5.24xlarge (96 vCPU, 384 GB) |
| Brokers per AZ | 2 |
| AZs | 3 |
| Total brokers per region | 6 |
| Storage per broker | 2 TB EBS (st1) |
| Total storage per region | 12 TB |
| Throughput per broker | ~200K msg/sec |
| Total throughput per region | ~1.2M msg/sec |
| Monthly cost per region | ~$10,800 (6 brokers × $1,800/broker) |

### EKS Cluster (Microservices + Match Workers)

| Component | Node Type | Nodes | vCPU/Mem | Monthly Cost |
|---|---|---|---|---|
| Fare Service | m6i.2xlarge | 6 | 8 vCPU, 32 GB each | $1,080 |
| Ride Service | m6i.2xlarge | 6 | 8 vCPU, 32 GB each | $1,080 |
| Location Service (Lambda) | — | — | — | $500 (invocation-based) |
| Notification Service | m6i.large | 4 | 2 vCPU, 8 GB each | $240 |
| Match Workers (KEDA) | m6i.4xlarge | 4-40 (auto-scaled) | 16 vCPU, 64 GB each | $960-$9,600 |
| Step Functions | — | — | — | $750 (state transitions) |
| **EKS control plane** | — | — | — | $216 |
| **Subtotal** | | | | **$4,826 - $13,466** |

### DynamoDB

| Table | RCU | WCU | Storage | Monthly Cost |
|---|---|---|---|---|
| Riders | 10,000 | 5,000 | 500 GB | $2,100 |
| Drivers | 10,000 | 5,000 | 1 TB | $2,600 |
| Rides | 50,000 | 50,000 | 5 TB | $8,500 |
| Fares | 20,000 | 20,000 | 1 TB | $3,800 |
| Ratings | 5,000 | 5,000 | 200 GB | $1,100 |
| DAX (Fare cache) | 3 nodes (r6g.large) | — | — | $420 |
| **Subtotal** | | | | **$18,520** |

### API Gateway

| Component | Metric | Monthly Cost |
|---|---|---|
| REST API requests | ~3B/month | $900 |
| WebSocket connections | 5M concurrent (per region) | $3,750 |
| WebSocket messages | ~52B/month (location updates) | $5,200 |
| **Subtotal** | | **$9,850** |

### Kinesis + S3 + Analytics

| Component | Metric | Monthly Cost |
|---|---|---|
| Kinesis Data Streams (location) | 50 shards | $1,100 |
| Kinesis Firehose | 50 TB/month | $1,000 |
| S3 (telemetry archive) | 50 TB | $1,150 |
| Athena (ad-hoc queries) | 10 TB scanned | $50 |
| **Subtotal** | | **$3,300** |

### Networking & Security

| Component | Monthly Cost |
|---|---|
| Route 53 | $50 |
| CloudFront | $200 |
| VPC Endpoints (8 per region) | $400 |
| KMS | $50 |
| Secrets Manager | $40 |
| NAT Gateways (3 per region) | $1,500 |
| **Subtotal** | **$2,240** |

### Observability

| Component | Monthly Cost |
|---|---|
| CloudWatch (metrics + logs) | $2,000 |
| X-Ray | $300 |
| OpenSearch (log aggregation) | $1,200 |
| **Subtotal** | **$3,500** |

## 5.2 Total Monthly Cost Estimate (Per Region)

| Category | Monthly Cost |
|---|---|
| ElastiCache (GEO + Lock) | $4,040 |
| Amazon MSK | $10,800 |
| EKS + Lambda + Step Functions | $4,826 - $13,466 |
| DynamoDB + DAX | $18,520 |
| API Gateway | $9,850 |
| Kinesis + S3 + Analytics | $3,300 |
| Networking & Security | $2,240 |
| Observability | $3,500 |
| **Total per region** | **$57,076 - $65,716** |
| **3 regions total** | **$171,228 - $197,148** |
| **Annual (3 regions)** | **~$2.05M - $2.37M** |

> **Note:** Costs are estimates based on us-east-1 pricing. Actual costs will vary based on usage patterns, Reserved Instances/Savings Plans, and data transfer. Using 3-year Reserved Instances can reduce compute costs by 40-60%.

## 5.3 Cost Optimization Levers

| Optimization | Savings | Implementation |
|---|---|---|
| Reserved Instances (EKS, MSK) | 40-60% | 3-year commitment on baseline capacity |
| Adaptive location updates | ~30% Redis + API GW | Reduce from 5s to 10s when idle |
| DynamoDB on-demand for spiky tables | 20-30% | Use for Fares/Ratings, provisioned for Rides |
| S3 Intelligent Tiering | 10-20% | Auto-move old telemetry to Glacier |
| Spot Instances for match workers | 60-70% | KEDA on Spot + fallback to on-demand |
| Graviton (r6g/m6g) instances | 20% | Already specified (ARM-based) |
