# 07. End-to-End Architectural Flow — All Components & AWS Services

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

This document traces the **complete request lifecycle** through every component and AWS service, from the moment a user opens the app to trip completion and data archival.

---

## Master Flow Index

| Flow # | Name | Trigger | End State |
|---|---|---|---|
| F1 | Driver Comes Online | Driver opens app | WebSocket established, location streaming |
| F2 | Driver Location Update (continuous) | Every 5 seconds | Redis GEOADD + Kinesis → S3 |
| F3 | Fare Estimation | Rider enters pickup + destination | Fare returned with price + ETA |
| F4 | Ride Request → Driver Matching | Rider confirms fare | Driver assigned or no-driver-available |
| F5 | Driver Accept/Decline | Driver responds to push | Ride status updated, rider notified |
| F6 | Trip In Progress (navigation + tracking) | Driver starts pickup | Real-time GPS telemetry to rider |
| F7 | Trip Completion + Fare Charge | Driver ends trip | Payment processed, receipt sent |
| F8 | Post-Trip Rating | Rider/driver rates each other | Rating stored, aggregates updated |
| F9 | Driver Goes Offline | Driver closes app | WebSocket closed, Redis entry removed |
| F10 | Surge Pricing Trigger | Demand > supply threshold | Multiplier updated, fares recalculated |
| F11 | Failure & Recovery Flows | Component failure | Graceful degradation or failover |

---

## F1: Driver Comes Online

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 1: Driver opens app and authenticates                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Driver Client (iOS/Android)                                                 │
│       │                                                                      │
│       │  1a. App requests credentials (phone + OTP or saved token)           │
│       │                                                                      │
│       ▼                                                                      │
│  AWS Cognito (User Pool)                                                     │
│       │                                                                      │
│       │  1b. Verify identity → issue JWT (access + ID token)                 │
│       │      TTL: 1 hour (refresh token: 30 days)                            │
│       │                                                                      │
│       ▼                                                                      │
│  Driver Client stores JWT securely (Keychain/Keystore)                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 2: Driver toggles "Go Online" → establish WebSocket connection          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Driver Client                                                               │
│       │                                                                      │
│       │  2a. DNS resolution for WebSocket endpoint                           │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon Route 53                                                             │
│       │                                                                      │
│       │  2b. Latency-based routing → returns nearest region's                │
│       │      API Gateway WebSocket endpoint URL                              │
│       │      e.g., wss://driver.us-east-1.api.rideapp.com                    │
│       │                                                                      │
│       ▼                                                                      │
│  AWS CloudFront (edge cache for TLS termination)                             │
│       │                                                                      │
│       │  2c. TLS termination at edge → forwards to API Gateway               │
│       │                                                                      │
│       ▼                                                                      │
│  AWS WAF + AWS Shield                                                        │
│       │                                                                      │
│       │  2d. Inspect for DDoS, SQLi, XSS → pass if clean                     │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon API Gateway (WebSocket API)                                          │
│       │                                                                      │
│       │  2e. $connect route triggered                                        │
│       │      → Extract JWT from query string or Sec-WebSocket-Protocol       │
│       │                                                                      │
│       ▼                                                                      │
│  AWS Lambda ($connect handler)                                               │
│       │                                                                      │
│       │  2f. Validate JWT with Cognito                                       │
│       │      → Verify signature, expiry, driver status                       │
│       │                                                                      │
│       │  2g. Check DynamoDB "Drivers" table                                  │
│       │      → Is driver active? Not suspended? Background check passed?     │
│       │                                                                      │
│       │  2h. Register WebSocket connection                                   │
│       │      → Write to DynamoDB "WebSocketConnections" table:               │
│       │        { connectionId, driverId, region, connectedAt }               │
│       │      → TTL: 1 hour (auto-cleanup if no heartbeat)                    │
│       │                                                                      │
│       │  2i. Return success → API Gateway accepts WebSocket upgrade          │
│       │                                                                      │
│       ▼                                                                      │
│  WebSocket connection ESTABLISHED                                            │
│  (API Gateway maintains persistent connection, bidirectional)                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ STEP 3: Driver status → "available" in geospatial index                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Driver Client                                                               │
│       │                                                                      │
│       │  3a. Send first location via WebSocket frame:                        │
│       │      { action: "updateLocation", data: { lat, long, ... } }          │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway WebSocket → route: "updateLocation"                             │
│       │                                                                      │
│       ▼                                                                      │
│  AWS Lambda (Location Ingest)                                                │
│       │                                                                      │
│       │  3b. Compute geohash from lat/long                                   │
│       │      → e.g., geohash "9q9" for San Francisco                         │
│       │      → Determine target Redis shard (shard = region mapping)         │
│       │                                                                      │
│       │  3c. ElastiCache Redis GEOADD                                       │
│       │      → GEOADD drivers:geohash:9q9 <long> <lat> driver_001            │
│       │      → Driver now visible in geospatial index                        │
│       │      → Latency: < 1ms                                                │
│       │                                                                      │
│       │  3d. DynamoDB "Drivers" table update                                │
│       │      → status: "available"                                           │
│       │      → lastSeenAt: timestamp                                         │
│       │      → Condition: driverId = "driver_001"                            │
│       │                                                                      │
│       │  3e. Kinesis Data Stream (async)                                    │
│       │      → PutRecord: driver-location-events stream                      │
│       │      → Partition key: driverId                                       │
│       │                                                                      │
│       ▼                                                                      │
│  Driver is now ONLINE and VISIBLE to ride matching                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F2: Driver Location Update (Continuous — 2M TPS)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ CONTINUOUS LOOP: Every 5 seconds (adaptive: 3s/5s/10s based on speed)        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Driver Client (GPS hardware)                                                │
│       │                                                                      │
│       │  1. Read GPS: lat, long, heading, speed, accuracy                   │
│       │                                                                      │
│       │  2. Determine update interval:                                       │
│       │      if speed > 60 km/h → 3s                                         │
│       │      elif speed > 20 km/h → 5s                                       │
│       │      else → 10s                                                      │
│       │      if region.surge_multiplier > 2.0 → force 3s                     │
│       │                                                                      │
│       │  3. Send WebSocket frame:                                            │
│       │      { action: "updateLocation",                                     │
│       │        data: { lat: 37.7749, long: -122.4194,                        │
│       │               heading: 145.5, speed: 12.3,                           │
│       │               timestamp: 1753574400000, accuracy: 8.5 } }            │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon API Gateway (WebSocket)                                              │
│       │                                                                      │
│       │  4. Route "updateLocation" → Lambda                                  │
│       │      → Connection ID identifies driver                               │
│       │      → No auth re-check (JWT validated on $connect)                  │
│       │                                                                      │
│       ▼                                                                      │
│  AWS Lambda (Location Ingest Function)                                       │
│       │                                                                      │
│       │  ┌─────────────────────────────────────────────────────────┐        │
│       │  │  SYNCHRONOUS PATH (hot, < 1ms)                          │        │
│       │  │                                                         │        │
│       │  │  5. Compute geohash from coordinates                    │        │
│       │  │     → lat=37.7749, long=-122.4194 → geohash="9q9h..."  │        │
│       │  │     → Determine Redis shard: shard_0 (us-east-1)        │        │
│       │  │                                                         │        │
│       │  │  6. ElastiCache for Redis (Geospatial Cluster)          │        │
│       │  │     → GEOADD drivers:geohash:9q9                        │        │
│       │  │         -122.4194 37.7749 driver_001                    │        │
│       │  │     → Updates Sorted Set member score                   │        │
│       │  │     → Old position overwritten (driver moves)           │        │
│       │  │     → Latency: < 1ms                                    │        │
│       │  │                                                         │        │
│       │  │  7. Return 200 OK to Lambda                             │        │
│       │  └─────────────────────────────────────────────────────────┘        │
│       │                                                                      │
│       │  ┌─────────────────────────────────────────────────────────┐        │
│       │  │  ASYNCHRONOUS PATH (fire-and-forget)                    │        │
│       │  │                                                         │        │
│       │  │  8. Amazon Kinesis Data Streams                         │        │
│       │  │     → Stream: "driver-location-events"                  │        │
│       │  │     → PutRecord:                                        │        │
│       │  │       { driverId, lat, long, heading, speed,            │        │
│       │  │         timestamp, region, geohash }                    │        │
│       │  │     → Partition key: driverId                           │        │
│       │  │     → Shards: 50 per region                             │        │
│       │  │                                                         │        │
│       │  │  9. Kinesis Data Firehose (consumer of Kinesis Stream)  │        │
│       │  │     → Batches records: 60s window or 15MB               │        │
│       │  │     → Converts to Parquet format                        │        │
│       │  │     → Adds partition columns: yyyy/mm/dd/region         │        │
│       │  │                                                         │        │
│       │  │  10. Amazon S3 (Data Lake)                              │        │
│       │  │      → s3://ride-telemetry/driver-locations/            │        │
│       │  │        yyyy/mm/dd/region/driver_001.parquet             │        │
│       │  │      → Lifecycle: Standard (30d) → IA (90d) → Glacier  │        │
│       │  │                                                         │        │
│       │  │  11. Downstream consumers of S3 data:                   │        │
│       │  │      → Amazon Athena: ad-hoc SQL queries                │        │
│       │  │      → Amazon SageMaker: demand prediction ML           │        │
│       │  │      → Amazon QuickSight: ops dashboards               │        │
│       │  │      → Amazon Redshift: long-term analytics warehouse   │        │
│       │  └─────────────────────────────────────────────────────────┘        │
│       │                                                                      │
│       ▼                                                                      │
│  Lambda returns 200 OK → API Gateway → WebSocket ACK to driver              │
│  (total round-trip: < 5ms p99)                                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

  PARALLEL: Heartbeat every 30 seconds
  ┌─────────────────────────────────────────────────────────────────┐
  │  Driver Client sends { action: "heartbeat" }                    │
  │  → Lambda updates DynamoDB WebSocketConnections TTL             │
  │  → If no heartbeat for 60s → Lambda triggers cleanup:           │
  │    → ZREM drivers:geohash:9q9 driver_001 (remove from Redis)    │
  │    → DynamoDB Drivers.status → "offline"                        │
  │    → Publish to MSK: driver_offline event                       │
  └─────────────────────────────────────────────────────────────────┘
```

---

## F3: Fare Estimation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RIDER enters pickup + destination → gets fare estimate                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Rider Client (iOS/Android/Web)                                              │
│       │                                                                      │
│       │  1. User enters pickup location (or uses current GPS)                │
│       │      and destination address                                         │
│       │                                                                      │
│       │  2. Geocode address → lat/long (via client-side Google Maps SDK)     │
│       │                                                                      │
│       │  3. POST /fare                                                       │
│       │      Body: { pickupLocation: { lat, long },                          │
│       │              destination: { lat, long },                             │
│       │              rideCategory: "X" }                                     │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon Route 53                                                             │
│       │  4. Latency-based routing → nearest API Gateway endpoint             │
│       ▼                                                                      │
│  Amazon CloudFront                                                           │
│       │  5. TLS termination at edge                                          │
│       ▼                                                                      │
│  AWS WAF + Shield                                                            │
│       │  6. Inspect request → pass if clean                                  │
│       ▼                                                                      │
│  Amazon API Gateway (REST API, HTTP)                                         │
│       │                                                                      │
│       │  7. Request validation:                                              │
│       │      → JWT auth (Cognito) — verify rider identity                    │
│       │      → Rate limiting: 10K RPS default, 20K burst                     │
│       │      → Request size validation                                       │
│       │      → API key / usage plan enforcement                              │
│       │                                                                      │
│       │  8. Route: POST /fare → Fare Service (EKS)                           │
│       │      → VPC Link to private EKS cluster                               │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon EKS — Fare Service (Go microservice)                                 │
│       │                                                                      │
│       │  9. Check DynamoDB DAX cache                                         │
│       │      → Cache key: hash(pickup, destination, rideCategory)            │
│       │      → TTL: 5 minutes                                                │
│       │                                                                      │
│       │      ┌── CACHE HIT ──────────────────────────────────┐               │
│       │      │  10a. Return cached fare (< 50ms)              │               │
│       │      │      → Skip to step 15                          │               │
│       │      └────────────────────────────────────────────────┘               │
│       │                                                                      │
│       │      ┌── CACHE MISS ─────────────────────────────────┐               │
│       │      │  10b. Continue to step 11                      │               │
│       │      └────────────────────────────────────────────────┘               │
│       │                                                                      │
│       │  11. Call Third-party Mapping API (Google Maps)                       │
│       │      → AWS VPC Endpoint (private connectivity, no public internet)    │
│       │      → API key from AWS Secrets Manager                              │
│       │      → Request: Distance Matrix API                                  │
│       │        GET /maps/api/distancematrix/json?                            │
│       │          origins=<pickup>&destinations=<dest>                        │
│       │      → Response: { distance: 12.5km, duration: 18min }               │
│       │      → Latency: 200-500ms                                            │
│       │                                                                      │
│       │  12. Apply pricing model                                             │
│       │      → Base fare: $5.00                                              │
│       │      → Per-mile: $1.50 × 12.5km = $18.75 (converted)                 │
│       │      → Per-minute: $0.25 × 18min = $4.50                             │
│       │      → Surge multiplier: check DynamoDB "SurgePricing" table         │
│       │        → If surge active: × 1.5 = $42.38                             │
│       │      → Total estimated fare: $28.25 (no surge) or $42.38 (surge)     │
│       │                                                                      │
│       │  13. Write Fare entity to DynamoDB "Fares" table                     │
│       │      → fareId: "fare_xyz789" (UUID)                                  │
│       │      → pickup, destination, estimatedPrice, estimatedTime            │
│       │      → surgeMultiplier, rideCategory                                 │
│       │      → TTL: 10 minutes (fare expires if not confirmed)               │
│       │      → DynamoDB Streams → triggers Lambda (analytics)                │
│       │                                                                      │
│       │  14. Cache fare in DAX                                               │
│       │      → Key: hash(pickup, destination, rideCategory)                  │
│       │      → TTL: 5 minutes                                                │
│       │                                                                      │
│       │  15. Return Fare to API Gateway                                      │
│       │      → Response: { fareId, estimatedPrice, estimatedTime,            │
│       │                 surgeMultiplier, rideCategory }                       │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway → Rider Client                                                  │
│       │                                                                      │
│       │  16. Rider sees fare estimate on screen                              │
│       │      → "Estimated fare: $28.25 — ETA: 18 min"                        │
│       │      → Rider can accept or modify destination                         │
│       │                                                                      │
│  TOTAL LATENCY: < 800ms (cache miss) / < 100ms (cache hit)                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F4: Ride Request → Driver Matching (Core Pipeline)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RIDER confirms fare → RIDE REQUEST → DRIVER MATCHING                         │
│ This is the most complex flow — 8 AWS services in the path.                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Rider Client                                                                 │
│       │                                                                      │
│       │  1. Rider taps "Confirm Ride" with fareId                            │
│       │                                                                      │
│       │  2. POST /rides                                                       │
│       │      Body: { fareId: "fare_xyz789" }                                  │
│       │      Headers: { Authorization: Bearer <JWT>,                          │
│       │                 Idempotency-Key: "uuid-abc-123" }                     │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon Route 53 → CloudFront → WAF → Shield                                 │
│       │  3. Edge routing + security (same as F3)                              │
│       ▼                                                                      │
│  Amazon API Gateway (REST)                                                   │
│       │                                                                      │
│       │  4. Auth + rate limiting + idempotency check                          │
│       │      → Cognito JWT validation                                         │
│       │      → Rate limit: 5 RPS per rider (prevent spam)                     │
│       │                                                                      │
│       │  5. Route: POST /rides → Ride Service (EKS via VPC Link)              │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon EKS — Ride Service (Go)                                              │
│       │                                                                      │
│       │  6. Validate fareId                                                  │
│       │      → DynamoDB "Fares" table: GetItem(fareId)                        │
│       │      → Check fare not expired (TTL)                                   │
│       │      → Check fare not already used (status field)                     │
│       │                                                                      │
│       │  7. Create Ride entity                                               │
│       │      → DynamoDB "Rides" table: PutItem                               │
│       │        ConditionExpression: attribute_not_exists(rideId)              │
│       │        Item: { rideId: "ride_abc123", fareId, riderId,                │
│       │               status: "requested", pickup, destination,               │
│       │               createdAt: timestamp, region: "us-east-1_sf" }          │
│       │      → DynamoDB Streams captures write event                         │
│       │                                                                      │
│       │  8. Publish ride request to Amazon MSK (Kafka)                       │
│       │      → Topic: "ride-requests"                                        │
│       │      → Partition key: region ("us-east-1_sf_bay")                    │
│       │      → Value: { rideId, fareId, pickup, destination,                 │
│       │               riderId, rideCategory, estimatedFare,                  │
│       │               timestamp, region }                                     │
│       │      → MSK writes to 3 AZs (RF=3, MinISR=2)                          │
│       │      → Ack: all (leader + 2 followers)                               │
│       │                                                                      │
│       │  9. Return 202 Accepted to rider                                     │
│       │      → Response: { rideId: "ride_abc123", status: "requested" }       │
│       │      → Rider UI shows "Finding your driver..."                        │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway → Rider Client (202 Accepted)                                   │
│                                                                              │
│  ── ASYNC PIPELINE BEGINS ──                                                 │
│                                                                              │
│  Amazon MSK — Kafka Topic: "ride-requests"                                   │
│       │                                                                      │
│       │  10. Consumer Group "match-workers" receives message                 │
│       │      → Partition: us-east-1_sf_bay                                   │
│       │      → KEDA-scaled EKS pods consume from assigned partitions         │
│       │                                                                      │
│       ▼                                                                      │
│  Amazon EKS — Match Worker (Go, KEDA auto-scaled)                            │
│       │                                                                      │
│       │  11. Idempotency check                                               │
│       │      → DynamoDB "Rides" table: GetItem(rideId)                       │
│       │      → If status != "requested" → skip (already processed)           │
│       │                                                                      │
│       │  12. Start AWS Step Functions execution                              │
│       │      → State machine: "RideMatchingStateMachine"                     │
│       │      → Input: { rideId, pickup: {lat, long}, region }                │
│       │      → Execution name: rideId (for idempotency)                      │
│       │                                                                      │
│       ▼                                                                      │
│  AWS Step Functions — Ride Matching State Machine                            │
│       │                                                                      │
│       │  ┌─────────────────────────────────────────────────────────────┐     │
│       │  │  STATE 1: Find Nearby Drivers (Lambda)                      │     │
│       │  │                                                             │     │
│       │  │  13. Lambda → ElastiCache Redis (Geospatial Cluster)        │     │
│       │  │      → GEOSEARCH drivers:geohash:9q9                        │     │
│       │  │          FROMLONLAT -122.4194 37.7749                       │     │
│       │  │          BY RADIUS 500 m ASC COUNT 10                       │     │
│       │  │      → Returns: [driver_001, driver_002, ..., driver_010]   │     │
│       │  │      → Each with distance from pickup                        │     │
│       │  │      → Latency: < 2ms                                        │     │
│       │  │                                                             │     │
│       │  │  14. Filter out busy/unavailable drivers                    │     │
│       │  │      → Check DynamoDB "Drivers" table for each              │     │
│       │  │        → status must be "available"                          │     │
│       │  │      → Or check Redis for active lock existence             │     │
│       │  │                                                             │     │
│       │  │  15. Return ranked driver list to Step Functions            │     │
│       │  └─────────────────────────────────────────────────────────────┘     │
│       │                                                                      │
│       │  ┌─────────────────────────────────────────────────────────────┐     │
│       │  │  STATE 2: Iterate Over Drivers (Loop)                       │     │
│       │  │                                                             │     │
│       │  │  For each driver[i] in ranked list:                         │     │
│       │  │                                                             │     │
│       │  │  ┌───────────────────────────────────────────────────────┐  │     │
│       │  │  │  STATE 2a: Acquire Lock (Lambda)                      │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  16. Lambda → ElastiCache Redis (Lock Cluster)        │  │     │
│       │  │  │      → SET lock:driver:driver_001 ride_abc123         │  │     │
│       │  │  │          NX PX 10000                                  │  │     │
│       │  │  │      → NX: only if key doesn't exist                  │  │     │
│       │  │  │      → PX: 10000ms TTL                                │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │      → "OK" = acquired → proceed to 2b                │  │     │
│       │  │  │      → nil = already locked → skip to driver[i+1]     │  │     │
│       │  │  └───────────────────────────────────────────────────────┘  │     │
│       │  │                                                             │     │
│       │  │  ┌───────────────────────────────────────────────────────┐  │     │
│       │  │  │  STATE 2b: Send Push Notification (Lambda)            │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  17. Lambda → Amazon SNS                              │  │     │
│       │  │  │      → Topic ARN: arn:aws:sns:us-east-1:...:driver    │  │     │
│       │  │  │      → Message: { rideId, pickup, fare, riderRating } │  │     │
│       │  │  │      → Target: driver_001's device endpoint           │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  18. Amazon SNS → Platform Application                 │  │     │
│       │  │  │      → iOS: SNS → APNs (Apple Push Notification)      │  │     │
│       │  │  │         → APNs delivers to driver's iPhone            │  │     │
│       │  │  │         → Push notification: "New ride request!       │  │     │
│       │  │  │            $28.25 — 2.3km away"                        │  │     │
│       │  │  │      → Android: SNS → FCM (Firebase Cloud Messaging)  │  │     │
│       │  │  │         → FCM delivers to driver's Android phone      │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  19. SNS delivery status → CloudWatch Logs            │  │     │
│       │  │  │      → Success/failure tracked for monitoring          │  │     │
│       │  │  └───────────────────────────────────────────────────────┘  │     │
│       │  │                                                             │     │
│       │  │  ┌───────────────────────────────────────────────────────┐  │     │
│       │  │  │  STATE 2c: Wait for Response (10 seconds)             │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  20. Step Functions Wait State                        │  │     │
│       │  │  │      → Duration: 10 seconds                           │  │     │
│       │  │  │      → NO compute cost (native Step Functions wait)   │  │     │
│       │  │  │      → State is durable (survives pod crashes)        │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  During this 10s window, three outcomes possible:     │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  OUTCOME A: Driver ACCEPTS                            │  │     │
│       │  │  │  ┌──────────────────────────────────────────────┐    │  │     │
│       │  │  │  │  Driver taps "Accept" on notification         │    │  │     │
│       │  │  │  │  → Driver Client sends:                       │    │  │     │
│       │  │  │  │    PATCH /rides/ride_abc123                   │    │  │     │
│       │  │  │  │    Body: { accept: true }                     │    │  │     │
│       │  │  │  │                                                  │    │  │     │
│       │  │  │  │  → API Gateway → Ride Service (EKS)            │    │  │     │
│       │  │  │  │  → Ride Service:                                │    │  │     │
│       │  │  │  │    a. DynamoDB "Rides" table: UpdateItem       │    │  │     │
│       │  │  │  │       status: "accepted", driverId: "driver_001" │  │     │
│       │  │  │  │       ConditionExpression: status = "requested" │    │  │     │
│       │  │  │  │    b. ElastiCache Redis (Lock): EVAL Lua DEL    │    │  │     │
│       │  │  │  │       → Release lock:driver:driver_001          │    │  │     │
│       │  │  │  │       → Only if value == ride_abc123            │    │  │     │
│       │  │  │  │    c. MSK: Publish to "trip-lifecycle"          │    │  │     │
│       │  │  │  │       → Event: driver_accepted                  │    │  │     │
│       │  │  │  │    d. API Gateway WebSocket → Rider Client       │    │  │     │
│       │  │  │  │       → Push event: "driver_assigned"           │    │  │     │
│       │  │  │  │       → { driver: { name, rating, vehicle,      │    │  │     │
│       │  │  │  │              plate, lat, long, eta_seconds } }  │    │  │     │
│       │  │  │  │    e. Step Functions: Receive callback           │    │  │     │
│       │  │  │  │       → State machine: SUCCESS → exit           │    │  │     │
│       │  │  │  │       → Execution status: "SUCCEEDED"           │    │  │     │
│       │  │  │  └──────────────────────────────────────────────┘    │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  OUTCOME B: Driver DECLINES                          │  │     │
│       │  │  │  ┌──────────────────────────────────────────────┐    │  │     │
│       │  │  │  │  Driver taps "Decline"                         │    │  │     │
│       │  │  │  │  → PATCH /rides/ride_abc123 { accept: false }  │    │  │     │
│       │  │  │  │  → Ride Service:                                │    │  │     │
│       │  │  │  │    a. Redis Lock: EVAL Lua DEL (release lock)   │    │  │     │
│       │  │  │  │    b. MSK: Publish "driver_declined"            │    │  │     │
│       │  │  │  │    c. Step Functions: callback → continue       │    │  │     │
│       │  │  │  │       → Loop to driver[i+1]                     │    │  │     │
│       │  │  │  └──────────────────────────────────────────────┘    │  │     │
│       │  │  │                                                       │  │     │
│       │  │  │  OUTCOME C: 10s TIMEOUT (no response)               │  │     │
│       │  │  │  ┌──────────────────────────────────────────────┐    │  │     │
│       │  │  │  │  Step Functions Wait expires                   │    │  │     │
│       │  │  │  │  → Redis Lock: auto-expires (TTL 10000ms)      │    │  │     │
│       │  │  │  │  → Driver_001 becomes available again          │    │  │     │
│       │  │  │  │  → MSK: Publish "driver_timeout"               │    │  │     │
│       │  │  │  │  → Step Functions: continue to driver[i+1]     │    │  │     │
│       │  │  │  └──────────────────────────────────────────────┘    │  │     │
│       │  │  └───────────────────────────────────────────────────────┘  │     │
│       │  │                                                             │     │
│       │  │  END OF LOOP:                                               │     │
│       │  │  → If driver accepted: state machine SUCCEEDED              │     │
│       │  │  → If all 10 drivers exhausted: state machine FAILED         │     │
│       │  └─────────────────────────────────────────────────────────────┘     │
│       │                                                                      │
│       │  ┌─────────────────────────────────────────────────────────────┐     │
│       │  │  STATE 3: Handle No Driver Available (Lambda)               │     │
│       │  │                                                             │     │
│       │  │  21. DynamoDB "Rides" table: UpdateItem                     │     │
│       │  │      → status: "no_driver_available"                        │     │
│       │  │                                                             │     │
│       │  │  22. API Gateway WebSocket → Rider Client                    │     │
│       │  │      → Push event: "no_driver_available"                     │     │
│       │  │      → Rider UI: "No drivers found. Try again?"             │     │
│       │  │                                                             │     │
│       │  │  23. MSK: Publish "trip_cancelled" to "trip-lifecycle"      │     │
│       │  └─────────────────────────────────────────────────────────────┘     │
│       │                                                                      │
│       ▼                                                                      │
│  Step Functions execution complete                                            │
│  → CloudWatch: execution metrics (duration, status, retries)                 │
│  → X-Ray: full distributed trace of all Lambda + Redis + SNS calls           │
│                                                                              │
│  TOTAL MATCHING LATENCY:                                                      │
│    Best case (first driver accepts): ~3-5 seconds                            │
│    Worst case (all 10 timeout): ~60 seconds (10 × 10s)                       │
│    SLA: < 60 seconds hard cutoff                                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F5: Driver Accept → Rider Notification (Sub-flow Detail)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ DRIVER accepts ride → RIDER gets notified                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Driver Client (responding to push notification)                             │
│       │                                                                      │
│       │  1. Driver taps "Accept"                                             │
│       │                                                                      │
│       │  2. PATCH /rides/ride_abc123                                         │
│       │      Body: { accept: true }                                          │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway (REST) → Ride Service (EKS)                                     │
│       │                                                                      │
│       │  3. DynamoDB "Rides" table: UpdateItem                               │
│       │      → SET status = "accepted"                                       │
│       │      → SET driverId = "driver_001"                                   │
│       │      → SET acceptedAt = timestamp                                    │
│       │      → ConditionExpression: status = "requested"                     │
│       │        (prevents race condition — only first accept wins)            │
│       │                                                                      │
│       │  4. ElastiCache Redis (Lock Cluster)                                 │
│       │      → EVAL (Lua script):                                            │
│       │        if redis.call("get","lock:driver:driver_001")=="ride_abc123" │
│       │        then return redis.call("del","lock:driver:driver_001")       │
│       │        else return 0 end                                             │
│       │      → Lock released — driver is now "busy"                          │
│       │                                                                      │
│       │  5. DynamoDB "Drivers" table: UpdateItem                             │
│       │      → SET status = "busy"                                           │
│       │      → SET currentRideId = "ride_abc123"                             │
│       │                                                                      │
│       │  6. ElastiCache Redis (Geospatial Cluster)                           │
│       │      → ZREM drivers:geohash:9q9 driver_001                           │
│       │      → Driver removed from available pool                            │
│       │      → No longer returned in GEOSEARCH results                       │
│       │                                                                      │
│       │  7. Amazon MSK — Topic: "trip-lifecycle"                             │
│       │      → Publish event:                                                │
│       │        { event: "driver_accepted",                                   │
│       │          rideId: "ride_abc123",                                      │
│       │          driverId: "driver_001",                                     │
│       │          timestamp: 1753574405000 }                                  │
│       │                                                                      │
│       │  8. Notify Rider via WebSocket                                       │
│       │      → Look up rider's WebSocket connection                          │
│       │        from DynamoDB "WebSocketConnections" table                    │
│       │      → API Gateway WebSocket: PostToConnection                       │
│       │      → Message:                                                      │
│       │        { event: "ride_status_update",                                │
│       │          data: { rideId, status: "driver_assigned",                  │
│       │            driver: { name, rating, vehicle, plate,                   │
│       │                     lat, long, eta_seconds } } }                     │
│       │                                                                      │
│       │  9. Return 200 OK to Driver Client                                   │
│       │      → Response includes pickup location coordinates                 │
│       │      → Driver app shows navigation button                            │
│       │                                                                      │
│       ▼                                                                      │
│  Rider Client receives WebSocket push                                        │
│       → UI updates: "Your driver is on the way!"                             │
│       → Map shows driver car icon moving toward pickup                        │
│       → ETA countdown starts                                                 │
│                                                                              │
│  Driver Client                                                               │
│       → Driver taps "Navigate to Pickup"                                     │
│       → Deeplink to Google Maps / Apple Maps with pickup coordinates         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F6: Trip In Progress (Navigation + Real-time Tracking)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ DRIVER navigates to pickup → trip in progress → real-time tracking            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PHASE A: Driver → Pickup Location                                           │
│                                                                              │
│  Driver Client                                                               │
│       │                                                                      │
│       │  1. Driver location updates continue (every 3-5s, now in "busy"      │
│       │     mode — not added to available geospatial pool)                   │
│       │                                                                      │
│       │  2. WebSocket frame: { action: "updateLocation",                     │
│       │      data: { lat, long, heading, speed, rideId: "ride_abc123" } }   │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway WebSocket → Lambda (Location Ingest)                            │
│       │                                                                      │
│       │  3. Lambda detects rideId in update → "trip tracking mode"           │
│       │                                                                      │
│       │  4. API Gateway WebSocket → Rider Client                             │
│       │      → PostToConnection (rider's connection)                         │
│       │      → Push: { event: "driver_location_update",                      │
│       │          data: { lat, long, heading, eta_seconds } }                 │
│       │      → Rider sees driver car moving on map in real-time              │
│       │                                                                      │
│       │  5. Kinesis Data Stream → S3 (telemetry archive)                     │
│       │      → Trip path recorded for:                                       │
│       │        - Dispute resolution                                          │
│       │        - Fare calculation verification                               │
│       │        - ML training (route optimization)                            │
│       │                                                                      │
│  Driver arrives at pickup                                                    │
│       │                                                                      │
│       │  6. Driver taps "Start Trip"                                         │
│       │      → PATCH /rides/ride_abc123 { status: "in_progress" }            │
│       │      → API Gateway → Ride Service (EKS)                              │
│       │      → DynamoDB "Rides": status → "in_progress"                      │
│       │      → MSK "trip-lifecycle": event "trip_started"                    │
│       │      → WebSocket → Rider: "Trip started!"                            │
│       │                                                                      │
│  PHASE B: Trip In Progress                                                   │
│                                                                              │
│  Both Driver + Rider clients                                                 │
│       │                                                                      │
│       │  7. Driver location updates continue (every 3s — faster for          │
│       │     accurate tracking)                                               │
│       │                                                                      │
│       │  8. Lambda (Location Ingest)                                         │
│       │      → Writes to Redis (for real-time rider display)                 │
│       │      → Writes to Kinesis (for trip path archive)                     │
│       │      → Pushes to rider via WebSocket (driver position)               │
│       │                                                                      │
│       │  9. Rider app shows:                                                 │
│       │      → Driver car moving on map                                      │
│       │      → Current ETA to destination                                    │
│       │      → Trip fare (incrementing if per-minute pricing)                │
│       │                                                                      │
│  PHASE C: Trip Completion                                                    │
│                                                                              │
│  Driver Client                                                               │
│       │                                                                      │
│       │  10. Driver taps "End Trip" at destination                           │
│       │                                                                      │
│       │  11. PATCH /rides/ride_abc123 { status: "completed" }                │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway → Ride Service (EKS)                                            │
│       │                                                                      │
│       │  12. DynamoDB "Rides": UpdateItem                                    │
│       │      → status: "completed"                                           │
│       │      → completedAt: timestamp                                        │
│       │      → actualFare: calculated from trip path + time                  │
│       │                                                                      │
│       │  13. Amazon MSK "trip-lifecycle": event "trip_completed"             │
│       │                                                                      │
│       │  14. Fare Service (EKS) — final fare calculation                     │
│       │      → Pull trip path from Kinesis/S3                                │
│       │      → Calculate actual distance + time                              │
│       │      → Apply surge multiplier (locked at request time)               │
│       │      → Final fare: $31.50                                            │
│       │                                                                      │
│       │  15. DynamoDB "Rides": UpdateItem                                    │
│       │      → actualFare: $31.50                                            │
│       │      → distanceKm: 14.2                                              │
│       │      → durationMin: 22                                               │
│       │                                                                      │
│       │  16. WebSocket → Rider: "Trip completed. Fare: $31.50"               │
│       │  17. WebSocket → Driver: "Trip completed. Earnings: $25.20"          │
│       │                                                                      │
│       │  18. DynamoDB "Drivers": UpdateItem                                  │
│       │      → status: "available"                                           │
│       │      → currentRideId: null                                           │
│       │                                                                      │
│       │  19. ElastiCache Redis (GEO): GEOADD                                 │
│       │      → Driver re-added to available pool at destination location     │
│       │                                                                      │
│       │  20. Payment processing (async)                                      │
│       │      → Lambda → Stripe API (via VPC Endpoint)                        │
│       │      → Charge rider's payment method                                 │
│       │      → Update DynamoDB "Rides": paymentStatus → "charged"            │
│       │      → If payment fails: Lambda → SNS → ops team + retry logic       │
│       │                                                                      │
│       ▼                                                                      │
│  Trip complete. Both parties prompted to rate each other.                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F7: Post-Trip Rating

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ RIDER and DRIVER rate each other post-trip                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Rider Client (or Driver Client)                                             │
│       │                                                                      │
│       │  1. POST /rides/ride_abc123/rate                                     │
│       │      Body: { rating: 5, comment: "Great driver!", role: "rider" }   │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway (REST) → Lambda (Rating Service)                                │
│       │                                                                      │
│       │  2. DynamoDB "Ratings" table: PutItem                                │
│       │      → ratingId: UUID                                                │
│       │      → rideId: "ride_abc123"                                         │
│       │      → raterId: "rider_001"                                          │
│       │      → ratedId: "driver_001"                                         │
│       │      → rating: 5                                                     │
│       │      → comment: "Great driver!"                                      │
│       │      → timestamp                                                     │
│       │                                                                      │
│       │  3. DynamoDB Streams → Lambda (aggregate updater)                    │
│       │      → Recalculate driver's average rating                           │
│       │      → DynamoDB "Drivers" table: UpdateItem                          │
│       │        → rating: 4.92 (new weighted average)                         │
│       │        → totalRatings: 1247                                          │
│       │                                                                      │
│       │  4. MSK "trip-lifecycle": event "ride_rated"                         │
│       │                                                                      │
│       │  5. Return 200 OK                                                    │
│       │                                                                      │
│       ▼                                                                      │
│  Rating stored. Driver's aggregate rating updated for future matching.       │
│  (Driver rating is a factor in ride matching algorithm priority)             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F8: Driver Goes Offline

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ DRIVER goes offline — cleanup flow                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Driver Client                                                               │
│       │                                                                      │
│       │  1. Driver toggles "Go Offline" or closes app                        │
│       │                                                                      │
│       │  2. WebSocket $disconnect route triggered                            │
│       │      (or heartbeat expires after 60s)                                │
│       │                                                                      │
│       ▼                                                                      │
│  API Gateway WebSocket → Lambda ($disconnect handler)                        │
│       │                                                                      │
│       │  3. DynamoDB "WebSocketConnections": DeleteItem                      │
│       │      → Remove connection record                                      │
│       │                                                                      │
│       │  4. ElastiCache Redis (GEO): ZREM                                    │
│       │      → ZREM drivers:geohash:9q9 driver_001                           │
│       │      → Driver removed from available pool                            │
│       │                                                                      │
│       │  5. DynamoDB "Drivers": UpdateItem                                   │
│       │      → status: "offline"                                             │
│       │      → lastSeenAt: timestamp                                         │
│       │                                                                      │
│       │  6. Amazon MSK "driver-location-events": event "driver_offline"      │
│       │      → Analytics: update active driver count                         │
│       │      → Surge pricing: recalculate supply/demand ratio                │
│       │                                                                      │
│       ▼                                                                      │
│  Driver fully offline. No longer matched to any rides.                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F9: Surge Pricing Trigger

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SURGE PRICING — demand exceeds supply in a geographic zone                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Amazon Kinesis Data Analytics (real-time stream processing)                 │
│       │                                                                      │
│       │  1. Continuously aggregates from Kinesis Data Streams:               │
│       │      → Count of ride requests per geohash cell per minute            │
│       │      → Count of available drivers per geohash cell                   │
│       │                                                                      │
│       │  2. If demand/supply ratio > 1.5 in any cell:                        │
│       │      → Trigger surge pricing update                                  │
│       │                                                                      │
│       ▼                                                                      │
│  AWS Lambda (Surge Pricing Calculator)                                       │
│       │                                                                      │
│       │  3. Calculate surge multiplier:                                      │
│       │      → ratio 1.5 → multiplier 1.2x                                  │
│       │      → ratio 2.0 → multiplier 1.5x                                  │
│       │      → ratio 3.0 → multiplier 2.0x                                  │
│       │      → Cap at 3.0x maximum                                           │
│       │                                                                      │
│       │  4. DynamoDB "SurgePricing" table: PutItem                           │
│       │      → geohash: "9q9"                                                │
│       │      → multiplier: 1.5                                               │
│       │      → activeFrom: timestamp                                         │
│       │      → expiresAt: timestamp + 15 min                                 │
│       │      → TTL: 30 minutes (auto-cleanup)                                │
│       │                                                                      │
│       │  5. Amazon EventBridge → SNS                                         │
│       │      → Notify Fare Service of surge update                           │
│       │      → Fare Service reads from DynamoDB on next fare request         │
│       │                                                                      │
│       │  6. WebSocket → all riders in affected zone                           │
│       │      → Push: { event: "surge_update",                                │
│       │          data: { multiplier: 1.5, zone: "9q9" } }                    │
│       │      → Rider app shows "Fares are higher due to high demand"         │
│       │                                                                      │
│       │  7. Also triggers adaptive location update:                          │
│       │      → All drivers in surge zone → update interval = 3s              │
│       │      → More precise location data for matching                       │
│       │                                                                      │
│       ▼                                                                      │
│  Surge pricing active. Fares automatically include multiplier.               │
│  Re-evaluated every 5 minutes. Removed when ratio drops below 1.2.           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F10: Complete AWS Service Inventory (All Flows Combined)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      COMPLETE AWS SERVICE STACK                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  EDGE / GLOBAL                                                               │
│  ├── Amazon Route 53 ─────────── Geo DNS, latency-based routing             │
│  ├── Amazon CloudFront ──────── CDN, TLS termination at edge                │
│  ├── AWS WAF ────────────────── DDoS, SQLi, XSS protection                   │
│  └── AWS Shield Advanced ────── Enterprise DDoS protection                   │
│                                                                              │
│  API LAYER                                                                   │
│  ├── Amazon API Gateway (REST) ─ POST /fare, POST /rides, PATCH /rides/:id │
│  ├── Amazon API Gateway (WS) ── Driver location, ride status push            │
│  └── Amazon Cognito ─────────── JWT auth for riders + drivers                │
│                                                                              │
│  COMPUTE LAYER                                                               │
│  ├── Amazon EKS (Go) ────────── Fare Service, Ride Service, Match Workers   │
│  ├── AWS Lambda ─────────────── Location ingest, $connect, Step Fn tasks     │
│  ├── KEDA (on EKS) ──────────── Kafka lag-based auto-scaling for workers     │
│  └── AWS Step Functions ─────── Ride matching state machine (durable)        │
│                                                                              │
│  CACHE / IN-MEMORY                                                           │
│  ├── ElastiCache Redis (GEO) ── 20 shards, GEOADD/GEOSEARCH, 2M TPS         │
│  ├── ElastiCache Redis (Lock) ─ 3 shards, SET NX PX, distributed locks      │
│  └── DynamoDB DAX ──────────── Fare estimate cache (< 50ms reads)            │
│                                                                              │
│  DATABASE                                                                    │
│  ├── Amazon DynamoDB ────────── Riders, Drivers, Rides, Fares, Ratings      │
│  │   ├── Global Tables ──────── Auto cross-region replication                │
│  │   ├── DynamoDB Streams ───── Change data capture → Lambda triggers        │
│  │   └── GSIs ───────────────── region, riderId, driverId, status            │
│  └── Amazon S3 ─────────────── Trip telemetry, ML training data, archives   │
│                                                                              │
│  MESSAGING / QUEUES                                                          │
│  ├── Amazon MSK (Kafka) ────── ride-requests, trip-lifecycle, driver-loc    │
│  ├── Amazon SNS ────────────── Push to APNs/FCM, ops alerts                  │
│  ├── Amazon SQS (DLQ) ──────── Dead letter queue for failed messages         │
│  └── Amazon EventBridge ────── Timers, surge triggers, scheduled events      │
│                                                                              │
│  STREAMING / ANALYTICS                                                       │
│  ├── Kinesis Data Streams ──── Driver location firehose (50 shards/region)   │
│  ├── Kinesis Data Firehose ─── Batch → Parquet → S3                          │
│  ├── Kinesis Data Analytics ── Real-time surge detection                     │
│  ├── Amazon Athena ─────────── Ad-hoc SQL on S3 data lake                    │
│  ├── Amazon Redshift ───────── Long-term analytics warehouse                 │
│  ├── Amazon SageMaker ──────── Demand prediction, route optimization ML      │
│  └── Amazon QuickSight ─────── Ops dashboards, business intelligence         │
│                                                                              │
│  ORCHESTRATION                                                               │
│  ├── AWS Step Functions ────── Ride matching state machine                   │
│  └── Amazon EventBridge ────── 30s no-show timer, surge triggers             │
│                                                                              │
│  OBSERVABILITY                                                               │
│  ├── Amazon CloudWatch ─────── Metrics, alarms, dashboards                   │
│  ├── AWS X-Ray ─────────────── Distributed tracing (API → Service → Data)   │
│  ├── Amazon OpenSearch ─────── Log aggregation and search                    │
│  └── AWS CloudTrail ────────── API audit trail                               │
│                                                                              │
│  SECURITY                                                                    │
│  ├── AWS KMS ──────────────── Encryption keys (DynamoDB, S3, MSK, EBS)      │
│  ├── AWS Secrets Manager ──── Google Maps API key, APNs/FCM credentials      │
│  ├── VPC Endpoints ────────── Private connectivity to AWS services           │
│  ├── AWS IAM ──────────────── Service-to-service auth, least privilege       │
│  └── Security Groups ──────── Network-level access control                   │
│                                                                              │
│  CI/CD                                                                       │
│  ├── AWS CodePipeline ─────── Build + deploy pipeline                        │
│  ├── Amazon ECR ───────────── Container image registry                       │
│  └── ArgoCD (on EKS) ──────── GitOps blue/green deployments                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## F11: End-to-End Component Interaction Matrix

| Component | Reads From | Writes To | Notifies | Triggered By |
|---|---|---|---|---|
| **Rider Client** | API Gateway (REST), API Gateway (WS) | — | — | User action |
| **Driver Client** | API Gateway (WS), SNS (APNs/FCM) | API Gateway (WS), API Gateway (REST) | — | GPS timer, push notification |
| **Route 53** | — | — | Rider/Driver Client | DNS query |
| **CloudFront** | — | — | API Gateway | HTTP request |
| **WAF + Shield** | — | — | CloudFront (block/pass) | HTTP request |
| **API Gateway (REST)** | Cognito (JWT verify) | — | EKS (Fare/Ride Service) | HTTP request |
| **API Gateway (WS)** | Cognito (on $connect) | DynamoDB (connection map) | Lambda, Rider/Driver Client | WebSocket frame |
| **Cognito** | — | — | API Gateway | Auth request |
| **Fare Service (EKS)** | DynamoDB (Fares), DAX, Google Maps API | DynamoDB (Fares), DAX | — | API Gateway |
| **Ride Service (EKS)** | DynamoDB (Rides, Fares) | DynamoDB (Rides), MSK, Redis (GEO ZREM), Redis (Lock DEL), API GW (WS push) | Rider/Driver via WS | API Gateway, Step Functions callback |
| **Location Service (Lambda)** | Redis (GEO) | Redis (GEOADD), Kinesis, DynamoDB (Drivers) | Rider via WS (driver position) | API Gateway WS |
| **Match Worker (EKS)** | MSK (consume), DynamoDB (Rides) | Step Functions (start execution) | — | MSK message |
| **Step Functions** | — | DynamoDB (via Lambda), MSK (via Lambda) | SNS (via Lambda), Rider via WS (via Lambda) | Match Worker |
| **Redis (GEO)** | — | Sorted Sets (GEOADD/ZREM) | — | Lambda, Ride Service |
| **Redis (Lock)** | — | String keys (SET NX PX / DEL) | — | Step Functions (via Lambda) |
| **Amazon MSK** | — | Kafka topics | Match Workers (consume) | Ride Service, Ride Service, Lambda |
| **Amazon SNS** | — | — | APNs/FCM → Driver Client | Step Functions (via Lambda) |
| **DynamoDB** | — | Tables + Streams | Lambda (via Streams) | All services |
| **Kinesis** | — | Streams | Firehose → S3 | Lambda (Location Ingest) |
| **EventBridge** | — | — | Lambda (surge, timers) | Schedule, Kinesis Analytics |
| **CloudWatch** | All services | — | SNS (ops alerts) | Metrics, alarms |
| **X-Ray** | All services | — | — | Trace headers |

---

## Quick Reference: Request → AWS Service Chain

### Fare Estimation (F3)
```
Rider → Route 53 → CloudFront → WAF → API Gateway (REST)
  → EKS (Fare Service) → DAX (cache check)
  → Google Maps API (distance/time)
  → DynamoDB (Fares table) → DAX (cache write)
  → API Gateway → Rider
```

### Ride Matching (F4)
```
Rider → Route 53 → CloudFront → WAF → API Gateway (REST)
  → EKS (Ride Service) → DynamoDB (Rides table)
  → MSK (ride-requests topic)
  → EKS (Match Worker) → Step Functions
    → Lambda → Redis GEO (GEOSEARCH)
    → Lambda → Redis Lock (SET NX PX)
    → Lambda → SNS → APNs/FCM → Driver
    → Wait 10s
    → [Driver accepts] → API Gateway → EKS (Ride Service)
      → DynamoDB (update ride) → Redis Lock (DEL) → Redis GEO (ZREM)
      → MSK (trip-lifecycle) → API Gateway WS → Rider
```

### Driver Location (F2)
```
Driver → Route 53 → CloudFront → WAF → API Gateway (WS)
  → Lambda (Location Ingest)
    → Redis GEO (GEOADD) [sync, < 1ms]
    → Kinesis Data Stream [async]
      → Kinesis Firehose → S3 (Parquet archive)
  → API Gateway WS → Rider (driver position push)
```

### Trip Completion (F6)
```
Driver → API Gateway (REST) → EKS (Ride Service)
  → DynamoDB (Rides: status=completed)
  → MSK (trip-lifecycle: trip_completed)
  → EKS (Fare Service: final fare calc)
  → DynamoDB (Rides: actualFare)
  → API Gateway WS → Rider (fare shown)
  → API Gateway WS → Driver (earnings shown)
  → DynamoDB (Drivers: status=available)
  → Redis GEO (GEOADD: driver back in pool)
  → Lambda → Stripe API (payment)
  → DynamoDB (Rides: paymentStatus=charged)
```
