# 1. Global Scale & Constraints Baseline

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

## Traffic & Load Parameters

| Parameter | Value | Notes |
|---|---|---|
| Active Drivers (S) | 10,000,000 | Concurrently connected via WebSocket |
| Location Update Frequency | 0.2 Hz (every 5s) | Per driver, fixed baseline |
| Raw Location Ingress | 2,000,000 writes/sec | S × 0.2 Hz = 2M TPS |
| Peak Ride Requests | 100,000/min/region | Localized surge periods |
| Ride-Matching Consistency | 1:1 mutual exclusion | No double-assignment ever |
| Matching TTL Window | 10,000ms (10s) | Auto-expire on no response |
| Matching SLA | < 60s end-to-end | Drop-off to fallback after timeout |

## Derived Capacity Calculations

```
Location Ingress: 10M drivers × 0.2 Hz = 2,000,000 writes/sec

Peak Ride Requests (20 surge regions): 100K × 20 = 2M/min ≈ 33,333/sec

Driver Notification Fan-out (5 drivers/request): 33,333 × 5 = 166,665/sec

WebSocket Connections: ~15M globally (10M drivers + 5M active riders)

Geospatial Queries: 33,333 GEOSEARCH/sec across all Redis shards
```

## Non-Functional Requirements → AWS Enforcement

| NFR | Target | AWS Mechanism |
|---|---|---|
| Low-latency matching | < 1 min match-or-fail | ElastiCache GEOSEARCH + Step Functions timeout |
| Strong consistency | No double-assignment | Redis `SET NX PX` distributed locks |
| High throughput at peak | 100K req from same location | MSK partitioned topics + EKS HPA |
| Security & GDPR | Encryption, PII isolation | KMS, VPC endpoints, DynamoDB encryption |
| Fault tolerance | Redundancy + failover | Multi-AZ, Multi-Region, Route 53 health checks |
| Observability | Monitoring + alerting | CloudWatch, X-Ray, OpenTelemetry |
| CI/CD zero downtime | Rolling deployments | EKS blue/green, CodePipeline, ArgoCD |
