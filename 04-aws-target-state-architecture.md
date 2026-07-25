# 4. End-to-End AWS Target State Architecture

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

## 4.1 Full Stack Architecture (Per Region)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        GLOBAL EDGE LAYER                             │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│  │ Route 53 │  │CloudFront│  │  AWS WAF │  │AWS Shield│           │
│  │(Geo DNS, │  │(CDN for  │  │(DDoS,    │  │Advanced  │           │
│  │ Latency  │  │ static   │  │ SQLi,XSS)│  │(DDoS)    │           │
│  │ Routing) │  │ assets)  │  │          │  │          │           │
│  └────┬─────┘  └────┬─────┘  └──────────┘  └──────────┘           │
│       │              │                                               │
└───────┼──────────────┼───────────────────────────────────────────────┘
        │              │
        ▼              ▼
┌───────────────────────────────────────────────────────────────────────┐
│                    REGION: us-east-1 (Virginia)                       │
│                                                                       │
│ ┌───────────────────────────────────────────────────────────────────┐ │
│ │ API LAYER                                                         │ │
│ │                                                                   │ │
│ │ ┌──────────────────┐  ┌─────────────────────────────────────────┐ │ │
│ │ │ API Gateway REST │  │ API Gateway WebSocket                    │ │ │
│ │ │ (HTTP API)       │  │ (Driver location, ride status push)      │ │ │
│ │ │                  │  │                                         │ │ │
│ │ │ POST /fare       │  │ $connect → Lambda (auth)                │ │ │
│ │ │ POST /rides      │  │ $disconnect → Lambda (cleanup)          │ │ │
│ │ │ PATCH /rides/:id │  │ updateLocation → Lambda → Redis GEOADD  │ │ │
│ │ │ POST /drivers/loc│  │ subscribeRide → Lambda → DynamoDB map   │ │ │
│ │ │                  │  │                                         │ │ │
│ │ │ Auth: Cognito    │  │ Auth: Cognito JWT on $connect           │ │ │
│ │ │ Throttling:      │  │ Connection limit: 100K per endpoint     │ │ │
│ │ │  10K RPS default │  │ (can request quota increase)            │ │ │
│ │ │  Burst: 20K      │  │                                         │ │ │
│ │ └────────┬─────────┘  └──────────────┬──────────────────────────┘ │ │
│ └──────────┼───────────────────────────┼────────────────────────────┘ │
│            │                           │                              │
│            ▼                           ▼                              │
│ ┌────────────────────────────────────────────────────────────────────┐│
│ │ MICROSERVICE LAYER (EKS Cluster — Multi-AZ)                       ││
│ │                                                                   ││
│ │ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────┐  ││
│ │ │ Fare       │ │ Ride       │ │ Location   │ │ Notification   │  ││
│ │ │ Service    │ │ Service    │ │ Service    │ │ Service        │  ││
│ │ │ (Go)       │ │ (Go)       │ │ (Go)       │ │ (Go)           │  ││
│ │ │            │ │            │ │            │ │                │  ││
│ │ │ - Fare calc│ │ - Ride CRUD│ │ - WS ingest│ │ - SNS publish  │  ││
│ │ │ - Mapping  │ │ - State    │ │ - Redis    │ │ - APNs/FCM     │  ││
│ │ │   API call │ │   machine  │ │   GEOADD   │ │ - SMS via SNS  │  ││
│ │ │ - DAX cache│ │ - MSK      │ │ - Adaptive │ │                │  ││
│ │ │            │ │   produce  │ │   interval │ │                │  ││
│ │ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └───────┬────────┘  ││
│ │       │              │              │                │            ││
│ │       │         ┌────┴────────────┐ │                │            ││
│ │       │         │ Match Workers   │ │                │            ││
│ │       │         │ (EKS + KEDA)    │ │                │            ││
│ │       │         │                 │ │                │            ││
│ │       │         │ - MSK consume   │ │                │            ││
│ │       │         │ - Redis GEO     │ │                │            ││
│ │       │         │   SEARCH        │ │                │            ││
│ │       │         │ - Redis Lock    │ │                │            ││
│ │       │         │   SET NX PX     │ │                │            ││
│ │       │         │ - Step Functions│ │                │            ││
│ │       │         │   trigger       │ │                │            ││
│ │       │         └────┬────────────┘ │                │            ││
│ └───────┼──────────────┼──────────────┼────────────────┼────────────┘│
│         │              │              │                │              │
│         ▼              ▼              ▼                ▼              │
│ ┌──────────────────────────────────────────────────────────────────┐ │
│ │ DATA LAYER                                                       │ │
│ │                                                                  │ │
│ │ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────┐ │ │
│ │ │ DynamoDB     │ │ ElastiCache  │ │ ElastiCache  │ │ Amazon   │ │ │
│ │ │              │ │ Redis        │ │ Redis        │ │ MSK      │ │ │
│ │ │ Tables:      │ │ (Geospatial) │ │ (Locks)      │ │ (Kafka)  │ │ │
│ │ │ - Riders     │ │              │ │              │ │          │ │ │
│ │ │ - Drivers    │ │ GEOADD/      │ │ SET NX PX    │ │ Topics:  │ │ │
│ │ │ - Rides      │ │ GEOSEARCH    │ │ EVAL Lua DEL │ │ - rides  │ │ │
│ │ │ - Fares      │ │              │ │              │ │ - trips  │ │ │
│ │ │ - Ratings    │ │ 20 shards    │ │ 3 shards     │ │ - loc    │ │ │
│ │ │              │ │ Multi-AZ     │ │ Multi-AZ     │ │ 6 brokers│ │ │
│ │ │ DAX cache    │ │              │ │              │ │ Multi-AZ │ │ │
│ │ │ GSIs on      │ │ 2M writes/s  │ │ 333K locks   │ │ 80 parts │ │ │
│ │ │ region,      │ │ < 2ms p99    │ │ 10s TTL      │ │ RF=3     │ │ │
│ │ │ riderId,     │ │ GEOSEARCH    │ │              │ │          │ │ │
│ │ │ driverId     │ │              │ │              │ │          │ │ │
│ │ └──────────────┘ └──────────────┘ └──────────────┘ └──────────┘ │ │
│ │                                                                  │ │
│ │ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐               │ │
│ │ │ Kinesis Data │ │ S3           │ │ Amazon SNS   │               │ │
│ │ │ Streams      │ │ (Data Lake)  │ │ + SQS        │               │ │
│ │ │              │ │              │ │              │               │ │
│ │ │ Driver loc   │ │ - Trip       │ │ - Push       │               │ │
│ │ │ firehose →   │ │   archive    │ │   topics     │               │ │
│ │ │ S3           │ │ - ML         │ │ - SQS DLQ    │               │ │
│ │ │              │ │   training   │ │   (failed    │               │ │
│ │ │              │ │ - Analytics  │ │    messages) │               │ │
│ │ └──────────────┘ └──────────────┘ └──────────────┘               │ │
│ └──────────────────────────────────────────────────────────────────┘ │
│                                                                       │
│ ┌──────────────────────────────────────────────────────────────────┐ │
│ │ ORCHESTRATION LAYER                                              │ │
│ │                                                                  │ │
│ │ ┌──────────────────┐  ┌────────────────────────────────────────┐ │ │
│ │ │ AWS Step         │  │ EventBridge                             │ │ │
│ │ │ Functions        │  │                                         │ │ │
│ │ │                  │  │ - Schedule timers (30s no-show cancel)  │ │ │
│ │ │ - Ride matching  │  │ - Surge pricing triggers                │ │ │
│ │ │   state machine  │  │ - Driver offline detection              │ │ │
│ │ │ - 10s Wait state │  │ - CloudWatch alarm → SNS ops alert      │ │ │
│ │ │ - Max 60s exec   │  │                                         │ │ │
│ │ └──────────────────┘  └────────────────────────────────────────┘ │ │
│ └──────────────────────────────────────────────────────────────────┘ │
│                                                                       │
│ ┌──────────────────────────────────────────────────────────────────┐ │
│ │ OBSERVABILITY LAYER                                              │ │
│ │                                                                  │ │
│ │ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────┐ │ │
│ │ │CloudWatch  │ │ X-Ray      │ │ OpenSearch │ │ CloudWatch     │ │ │
│ │ │ Metrics    │ │ (Distributed│ │ (Logs)     │ │ Alarms + SNS   │ │ │
│ │ │            │ │  Tracing)  │ │            │ │                │ │ │
│ │ │ - TPS      │ │ - API →    │ │ - App logs │ │ - Redis memory │ │ │
│ │ │ - Latency  │ │   Service  │ │ - Access   │ │   > 80%        │ │ │
│ │ │ - Error    │ │   → Data   │ │   logs     │ │ - Kafka lag    │ │ │
│ │ │   rate     │ │   → Data   │ │ - Audit    │ │   > 10K        │ │ │
│ │ │ - Kafka    │ │            │ │   trail    │ │ - Error rate   │ │ │
│ │ │   lag      │ │            │ │            │ │   > 1%         │ │ │
│ │ └────────────┘ └────────────┘ └────────────┘ └────────────────┘ │ │
│ └──────────────────────────────────────────────────────────────────┘ │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

## 4.2 Request Flow: Fare Estimation

```
Rider Client
  │
  1. POST /fare { pickupLocation, destination }
  │
  ▼
API Gateway (REST)
  │
  2. Auth (Cognito JWT verify) + Rate limiting (10K RPS)
  │
  ▼
Fare Service (EKS Pod, Go)
  │
  3. Check DAX cache for route (pickup → destination hash)
  │  → Cache HIT: return cached fare (< 50ms)
  │  → Cache MISS: continue
  │
  4. Call Google Maps API (via VPC Endpoint + Secrets Manager for API key)
  │  → Get distance + travel time
  │
  5. Apply pricing model (base + per-mile + per-minute + surge multiplier)
  │
  6. Write Fare entity to DynamoDB (Fares table)
  │
  7. Cache fare in DAX (TTL: 5 minutes)
  │
  8. Return Fare { fareId, estimatedPrice, estimatedTime, surgeMultiplier }
  │
  ▼
API Gateway → Rider Client
```

## 4.3 Request Flow: Ride Request → Driver Matching (Full Pipeline)

```
Rider Client
  │
  1. POST /rides { fareId }
  │
  ▼
API Gateway (REST)
  │
  2. Auth + Rate limiting
  │
  ▼
Ride Service (EKS Pod, Go)
  │
  3. Validate fareId (DynamoDB Fares table)
  4. Create Ride entity (DynamoDB Rides table, status: "requested")
  5. Publish ride request to MSK topic "ride-requests"
  │    → Partition key: region (e.g., "us-east-1_sf_bay")
  │
  ▼
MSK Kafka Topic: "ride-requests" (Partition: us-east-1_sf_bay)
  │
  6. Match Worker (EKS Pod, KEDA auto-scaled) consumes message
  │
  ▼
Match Worker
  │
  7. Trigger Step Functions state machine execution
  │    → Input: { rideId, pickup, rankedDrivers: [] }
  │
  ▼
Step Functions: Ride Matching State Machine
  │
  8. Step 1: Lambda → Redis GEOSEARCH
  │    → GEOSEARCH drivers:geohash:9q9 FROMLONLAT <pickup> BY RADIUS 500m ASC COUNT 10
  │    → Returns: [driver_001, driver_002, ..., driver_010]
  │
  9. Step 2: Iterate over driver list (sequential)
  │    │
  │    ├── For driver_001:
  │    │   ├── Lambda → Redis SET lock:driver:driver_001 ride_abc123 NX PX 10000
  │    │   │   → "OK" (acquired)
  │    │   ├── Lambda → SNS Publish (push notification to driver_001)
  │    │   │   → SNS → APNs (iOS) or FCM (Android)
  │    │   ├── Wait state: 10 seconds
  │    │   │
  │    │   ├── Branch A: Driver accepts (PATCH /rides/:rideId via API Gateway)
  │    │   │   → Ride Service updates DynamoDB (status: "accepted")
  │    │   │   → Lambda → Redis EVAL (Lua DEL lock)
  │    │   │   → Lambda → WebSocket push to rider (driver_assigned event)
  │    │   │   → State machine: SUCCESS → exit
  │    │   │
  │    │   ├── Branch B: Driver declines (PATCH /rides/:rideId { accept: false })
  │    │   │   → Lambda → Redis EVAL (Lua DEL lock)
  │    │   │   → Continue to driver_002
  │    │   │
  │    │   └── Branch C: 10s timeout (no response)
  │    │       → Lock auto-expires in Redis (TTL)
  │    │       → Continue to driver_002
  │    │
  │    ├── For driver_002: (repeat steps above)
  │    ├── ...
  │    └── For driver_010: (last driver)
  │
  10. If all drivers exhausted:
  │    → Update DynamoDB (status: "no_driver_available")
  │    → WebSocket push to rider (no_driver event)
  │    → State machine: FAIL → exit
  │
  ▼
Rider Client receives WebSocket event:
  → "driver_assigned" (success) OR "no_driver_available" (failure)
```

## 4.4 Request Flow: Driver Location Update (2M TPS Write Path)

```
Driver Client (every 5 seconds)
  │
  1. WebSocket frame: { action: "updateLocation", data: { lat, long, heading, speed } }
  │
  ▼
API Gateway WebSocket
  │
  2. Route: updateLocation → Lambda (location ingest)
  │
  ▼
Lambda (Location Ingest Function)
  │
  3. Determine geohash shard from lat/long
  │    → e.g., geohash "9q9" → Shard 0 (us-east-1)
  │
  4. ElastiCache Redis GEOADD (sync, < 1ms)
  │    → GEOADD drivers:geohash:9q9 <long> <lat> driver_001
  │    → Updates Sorted Set score (52-bit geohash integer)
  │
  5. Kinesis Data Stream (async, fire-and-forget)
  │    → PutRecord to "driver-location-events" stream
  │    → Partition key: driverId
  │
  ▼
Kinesis Data Stream → Kinesis Firehose → S3
  │
  6. Firehose batches records (60s or 15MB)
  │    → Converts to Parquet format
  │    → Writes to S3: s3://telemetry/driver-locations/yyyy/mm/dd/
  │    → Used for ML training, analytics, audit trail
  │
  ▼
S3 Data Lake
  │
  7. Athena queries for historical analysis
  8. SageMaker for demand prediction models
  9. QuickSight dashboards for ops team
```

## 4.5 Cross-Region Replication Strategy

```
                    ┌──────────────────┐
                    │   Route 53       │
                    │   (Geo DNS +     │
                    │    Latency       │
                    │    Routing)      │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
     ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
     │  us-east-1   │ │  eu-west-1   │ │  ap-south-1  │
     │  (Virginia)  │ │  (Ireland)   │ │  (Mumbai)    │
     │              │ │              │ │              │
     │ Full stack:  │ │ Full stack:  │ │ Full stack:  │
     │ - API GW     │ │ - API GW     │ │ - API GW     │
     │ - EKS        │ │ - EKS        │ │ - EKS        │
     │ - Redis GEO  │ │ - Redis GEO  │ │ - Redis GEO  │
     │ - Redis Lock │ │ - Redis Lock │ │ - Redis Lock │
     │ - MSK        │ │ - MSK        │ │ - MSK        │
     │ - DynamoDB   │ │ - DynamoDB   │ │ - DynamoDB   │
     │   (Global    │ │   (Global    │ │   (Global    │
     │    Tables)   │ │    Tables)   │ │    Tables)   │
     └──────────────┘ └──────────────┘ └──────────────┘
             │                │                │
             └────────────────┼────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │ DynamoDB Global   │
                    │ Tables             │
                    │ (Auto-replicates  │
                    │  Riders, Drivers, │
                    │  Rides, Fares     │
                    │  across regions)  │
                    └───────────────────┘

  Redis: ElastiCache Global Datastore
    → Cross-region read replicas for disaster recovery
    → Primary writes stay in-region (no cross-region write latency)

  MSK: No cross-region replication (regional isolation)
    → Each region has its own MSK cluster
    → Trip lifecycle events archived to S3 with Cross-Region Replication
```

## 4.6 AWS Service Summary

| Layer | AWS Service | Purpose | Scale |
|---|---|---|---|
| Edge | Route 53 | Geo DNS, latency routing | Global |
| Edge | CloudFront | CDN for static assets | Global |
| Edge | AWS WAF + Shield | DDoS, SQLi, XSS protection | Global |
| API | API Gateway REST | REST endpoints (fare, rides, drivers) | Per-region |
| API | API Gateway WebSocket | Real-time bidirectional (location, status) | Per-region |
| Auth | Cognito | JWT auth for riders + drivers | Per-region |
| Compute | EKS (Go microservices) | Fare, Ride, Location, Notification services | Per-region, Multi-AZ |
| Compute | Lambda | Redis ingest, Step Functions tasks, event handlers | Per-region |
| Compute | EKS + KEDA | Match workers (Kafka consumers, auto-scaled) | Per-region, Multi-AZ |
| Cache | ElastiCache Redis (GEO) | Driver location geospatial index | 20 shards globally |
| Cache | ElastiCache Redis (Lock) | Distributed mutual exclusion locks | 3 shards per region |
| Cache | DynamoDB DAX | Fare estimate cache | Per-region |
| Database | DynamoDB (Global Tables) | Riders, Drivers, Rides, Fares, Ratings | Multi-region replication |
| Queue | Amazon MSK (Kafka) | Ride requests, trip lifecycle, location events | 6 brokers per region |
| Queue | SQS (DLQ) | Dead letter queue for failed messages | Per-region |
| Notification | Amazon SNS | Push to APNs/FCM, SMS, ops alerts | Per-region |
| Orchestration | Step Functions | Ride matching state machine (durable) | Per-region |
| Orchestration | EventBridge | Timers, scheduled events, surge triggers | Per-region |
| Streaming | Kinesis Data Streams | Driver location firehose | Per-region |
| Storage | S3 | Telemetry archive, ML training data, trip records | Per-region + CRR |
| Analytics | Athena + Redshift | Historical queries, analytics | Per-region |
| ML | SageMaker | Demand prediction, surge forecasting | Primary region |
| Observability | CloudWatch | Metrics, alarms, dashboards | Per-region |
| Observability | X-Ray | Distributed tracing | Per-region |
| Observability | OpenSearch | Log aggregation and search | Per-region |
| Security | KMS | Encryption keys for all services | Per-region |
| Security | Secrets Manager | API keys (Google Maps, APNs, FCM) | Per-region |
| Security | VPC Endpoints | Private connectivity to AWS services | Per-region |
| CI/CD | CodePipeline + ArgoCD | Blue/green deployments on EKS | Primary region |
