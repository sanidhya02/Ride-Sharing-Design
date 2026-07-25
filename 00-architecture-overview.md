# Production-Grade AI System Architecture: Hyper-Scale Ride-Sharing Platform

> **Reference Framework:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)
> **Cloud Provider:** AWS (full native mapping)
> **Architecture Version:** 1.0 — GLM 5.2 Production-Grade Blueprint

## Document Index

| # | Document | Description |
|---|---|---|
| 01 | [Scale & Constraints Baseline](./01-scale-and-constraints.md) | Traffic parameters, capacity calculations, NFR → AWS enforcement |
| 02 | [Product Discovery Integration](./02-product-discovery-integration.md) | Persona → SLA mapping, PRD → microservice trace, streaming data contracts |
| 03 | [Design Patterns → AWS Matrix](./03-design-patterns-aws-matrix.md) | Pattern A (Redis GEO), B (Distributed Locks), C (MSK + EKS), D (Step Functions) |
| 04 | [AWS Target State Architecture](./04-aws-target-state-architecture.md) | Full stack diagram, request flows, cross-region replication, service summary |
| 05 | [Capacity Planning & Financials](./05-capacity-and-financials.md) | Resource sizing, monthly cost estimates, optimization levers |
| 06 | [Failure Mode & Resilience](./06-failure-mode-and-resilience.md) | Failure matrix, resilience patterns, DR plan, monitoring, security |
| 07 | [End-to-End Flow](./07-end-to-end-flow.md) | All 11 flows F1-F11, full AWS service inventory, component interaction matrix |

## Architecture Summary

```
                    ┌─────────────┐
                    │  Route 53   │  Geo DNS + Latency Routing
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │us-east-1 │    │eu-west-1 │    │ap-south-1│
    │          │    │          │    │          │
    │API GW    │    │API GW    │    │API GW    │
    │(REST+WS) │    │(REST+WS) │    │(REST+WS) │
    │          │    │          │    │          │
    │EKS       │    │EKS       │    │EKS       │
    │- Fare    │    │- Fare    │    │- Fare    │
    │- Ride    │    │- Ride    │    │- Ride    │
    │- Match   │    │- Match   │    │- Match   │
    │- Notif   │    │- Notif   │    │- Notif   │
    │          │    │          │    │          │
    │Redis GEO │    │Redis GEO │    │Redis GEO │
    │(7 shards)│    │(7 shards)│    │(6 shards)│
    │          │    │          │    │          │
    │Redis Lock│    │Redis Lock│    │Redis Lock│
    │(3 shards)│    │(3 shards)│    │(3 shards)│
    │          │    │          │    │          │
    │MSK       │    │MSK       │    │MSK       │
    │(6 brokers│    │(6 brokers│    │(6 brokers│
    │ 80 parts)│    │ 80 parts)│    │ 80 parts)│
    │          │    │          │    │          │
    │Step Func │    │Step Func │    │Step Func │
    │(Matching)│    │(Matching)│    │(Matching)│
    └────┬─────┘    └────┬─────┘    └────┬─────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
                ┌────────┴────────┐
                │ DynamoDB Global │
                │ Tables           │
                │ (Riders, Drivers,│
                │  Rides, Fares,   │
                │  Ratings)        │
                └─────────────────┘
```

## Key Design Decisions

| Decision | Rationale | Alternative Considered |
|---|---|---|
| Redis for geospatial (not PostGIS) | 2M TPS write load; in-memory GEOSEARCH < 2ms | PostGIS (too slow for write volume) |
| Separate Redis cluster for locks | Isolate critical lock ops from high-volume geo writes | Single cluster (risk of cross-impact) |
| MSK Kafka (not SQS) | Geographic partitioning, consumer offset tracking, replay | SQS (simpler but less control) |
| Step Functions (not Temporal) | Zero ops overhead, free Wait states, native AWS integration | Temporal (more flexible but higher ops) |
| DynamoDB Global Tables (not Aurora) | Auto cross-region replication, single-digit ms latency | Aurora Global (stronger consistency but less scalable) |
| API Gateway WebSocket (not ALB+WS) | Native WebSocket support, Lambda integration, auto-scaling | ALB + custom WS server (more ops) |
| KEDA for match worker autoscaling | Kafka lag-based scaling, native EKS integration | HPA on CPU (reactive, not predictive) |

## Scale Metrics

| Metric | Value |
|---|---|
| Concurrent WebSocket connections | ~15M globally |
| Location writes per second | 2M TPS |
| Peak ride requests per second | ~33K (global surge) |
| Redis GEOSEARCH latency (p99) | < 2ms |
| Lock acquisition latency (p99) | < 1ms |
| Matching SLA | < 60s end-to-end |
| Monthly infrastructure cost (3 regions) | ~$171K - $197K |
| Annual infrastructure cost | ~$2.05M - $2.37M |
