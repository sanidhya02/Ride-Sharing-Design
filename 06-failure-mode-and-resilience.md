# 6. Failure Mode & Resilience Analysis

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

## 6.1 Failure Mode Matrix

| Failure | Impact | Detection | Mitigation | Recovery Time |
|---|---|---|---|---|
| Redis GEO shard failure | Location queries fail for one region | ElastiCache automatic failover | Multi-AZ replica promotion | < 30s |
| Redis Lock shard failure | Double-assignment risk | CloudWatch alarm on node health | Multi-AZ replica promotion; locks are TTL-bound (max 10s stale) | < 30s |
| MSK broker failure | Partition reassignment | MSK automatic detection | Remaining brokers in AZ pick up partitions; consumer rebalance | < 60s |
| EKS node failure | Match worker pods restart | Kubernetes health probes | Pods rescheduled to healthy nodes; Kafka offset resume | < 30s |
| API Gateway WebSocket disconnect | Drivers lose connection | Client-side heartbeat (15s) | Client auto-reconnect with exponential backoff; SQS DLQ for missed messages | < 15s |
| Step Functions timeout | Ride match exceeds 60s | CloudWatch alarm on execution duration | State machine auto-fails; ride status → "no_driver_available"; rider notified | Immediate |
| DynamoDB throttling | Ride/fare writes rejected | CloudWatch ConsumedCapacity alarm | Switch to on-demand capacity; DAX absorbs read load | < 5 min |
| Region failure | Entire region offline | Route 53 health check | Route 53 failover to standby region; DynamoDB Global Tables already replicated | < 5 min |
| SNS/APNs delivery failure | Driver doesn't receive notification | SNS delivery status logs | Step Functions 10s timeout → auto-move to next driver | 10s |
| Lambda cold start | Location ingest latency spike | X-Ray trace analysis | Provisioned concurrency for location ingest functions | < 1s |

## 6.2 Resilience Patterns Applied

### Multi-AZ Redundancy
- Every stateful service (Redis, MSK, DynamoDB) replicates across 3 AZs
- EKS nodes spread across all AZs via node affinity rules
- API Gateway automatically Multi-AZ

### Multi-Region Active-Active
- 3 active regions (us-east-1, eu-west-1, ap-south-1)
- DynamoDB Global Tables for automatic cross-region replication
- Route 53 latency-based routing directs users to nearest region
- Redis Global Datastore for cross-region read replicas (DR only)

### Graceful Degradation
```
If Redis GEO is down:
  → Fall back to DynamoDB with geohash GSI (higher latency, but functional)
  → CloudWatch alarm triggers, ops team notified

If MSK is down:
  → SQS as fallback queue for ride requests (lower throughput)
  → Match workers switch to SQS consumer mode
  → MSK restored from EBS snapshots

If Step Functions is down:
  → Match workers fall back to in-process timeout handling
  → Less durable but maintains matching capability
  → State recovery on Step Functions restoration

If DynamoDB is down:
  → DAX cache serves recent reads (stale but functional)
  → Writes buffered in Kafka → replayed on recovery
  → Global Table replica in another region takes over
```

### Circuit Breakers
- Fare Service → Google Maps API: circuit breaker with 5 failure threshold
- Match Worker → Redis: circuit breaker with 3 failure threshold, 10s reset
- Notification Service → APNs/FCM: circuit breaker with 10 failure threshold

### Idempotency
- All API endpoints accept `Idempotency-Key` header
- DynamoDB conditional writes (`attribute_not_exists(rideId)`)
- Kafka consumers check DynamoDB state before processing (at-least-once + idempotent)

## 6.3 Disaster Recovery Plan

| Component | RPO | RTO | Strategy |
|---|---|---|---|
| DynamoDB (Global Tables) | < 1s | < 5 min | Automatic cross-region replication |
| Redis (GEO) | 0 (ephemeral) | < 30s | Multi-AZ failover; data is transient |
| Redis (Lock) | 0 (ephemeral) | < 30s | Multi-AZ failover; locks TTL-bound |
| MSK | 0 (within AZ) | < 60s | Broker failover; EBS persistence |
| S3 | 0 | < 5 min | Cross-Region Replication enabled |
| EKS | N/A | < 5 min | Auto-scaling group recreates nodes |

## 6.4 Monitoring & Alerting

| Alarm | Threshold | Action |
|---|---|---|
| Redis GEO memory | > 80% | SNS → ops team |
| Redis GEO write latency | p99 > 5ms | SNS → ops team |
| Redis Lock error rate | > 0.1% | SNS → ops team (critical) |
| MSK consumer lag | > 10,000 messages | KEDA scale-up + SNS alert |
| EKS pod restart count | > 3 in 5 min | SNS → ops team |
| API Gateway 4xx/5xx rate | > 1% | SNS → ops team |
| Step Functions failed executions | > 5% | SNS → ops team |
| DynamoDB throttled requests | > 0 | SNS → ops team (critical) |
| WebSocket connection drop rate | > 5% | SNS → ops team |
| Matching SLA breach (> 60s) | > 1% of rides | SNS → ops team (critical) |

## 6.5 Security Posture

| Layer | Control |
|---|---|
| Network | VPC with private subnets for all data services; VPC Endpoints for AWS API calls |
| Encryption in transit | TLS 1.2+ on all connections (API GW, Redis, MSK, DynamoDB) |
| Encryption at rest | KMS-managed keys for DynamoDB, S3, EBS, MSK |
| Authentication | Cognito JWT for all API calls; IAM roles for service-to-service |
| Secrets | Secrets Manager for Google Maps API key, APNs/FCM credentials |
| PII isolation | Driver/rider PII in separate DynamoDB tables with restricted IAM access |
| Audit trail | CloudTrail for all API calls; DynamoDB Streams for data changes |
| GDPR compliance | Right-to-erasure via DynamoDB delete + S3 lifecycle policy |
| DDoS protection | AWS Shield Advanced + WAF rate-based rules |
