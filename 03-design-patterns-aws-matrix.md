# 3. Hello Interview Design Patterns → AWS Deployment Matrix

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

---

## Pattern A: In-Memory Geospatial Data Stores for High-Frequency Ingress

> **Hello Interview:** "Great Solution: Real-Time In-Memory Geospatial Data Store" — Use Redis with geohashing and GEOADD/GEOSEARCH commands.

### Problem
2M writes/sec of driver location pings would overwhelm any traditional database. Full-table proximity scans on lat/long are non-starters at this scale.

### AWS Solution: Amazon ElastiCache for Redis (Clustered Mode, Multi-AZ)

### Architecture

```
ELASTICACHE FOR REDIS — GEOSPATIAL CLUSTER (Multi-AZ, Cluster Mode On)

┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐
│  Shard 0  │  │  Shard 1  │  │  Shard 2  │  │  Shard N  │
│ (N.America│  │ (Europe)  │  │ (Asia)    │  │ (S.America│
│  East)    │  │           │  │           │  │  /Oceania)│
├───────────┤  ├───────────┤  ├───────────┤  ├───────────┤
│ Primary   │  │ Primary   │  │ Primary   │  │ Primary   │
│ (us-east-1)│  │ (eu-west-1)│  │(ap-south-1)│  │(sa-east-1)│
│   │       │  │   │       │  │   │       │  │   │       │
│ Replica   │  │ Replica   │  │ Replica   │  │ Replica   │
│ (us-east-2)│  │ (eu-west-2)│  │(ap-southeast)│  │(sa-east-2)│
└───────────┘  └───────────┘  └───────────┘  └───────────┘

Each shard handles a geographic region via Redis Cluster slots.
Geohash prefix determines shard routing.

Data Structure: Redis Sorted Set per geohash cell
┌────────────────────────────────────────────────────┐
│ ZSET: "drivers:geohash:9q9" (San Francisco area)   │
│ ┌────────────────┬──────────────────────────────┐  │
│ │ Member         │ Score (52-bit geohash int)   │  │
│ ├────────────────┼──────────────────────────────┤  │
│ │ driver_001     │ 4021470947362                │  │
│ │ driver_002     │ 4021470947400                │  │
│ │ driver_003     │ 4021470947500                │  │
│ └────────────────┴──────────────────────────────┘  │
└────────────────────────────────────────────────────┘

Commands:
  GEOADD  drivers:geohash:9q9 <long> <lat> driver_001
  GEOSEARCH drivers:geohash:9q9 FROMLONLAT -122.4194 37.7749
            BY RADIUS 500 m ASC COUNT 10
```

### Implementation Details

**Geohashing Strategy:**
- 52-bit integer geohash as Sorted Set score (Redis GEOADD internal representation)
- Precision level 7 (~153m × 153m grid cells) for urban matching
- Each geographic region gets its own Redis shard group, keyed by geohash prefix
- Cross-region queries avoided — drivers near borders replicated to both shards

**Write Path (2M TPS):**
```
Driver Client (WebSocket)
  → API Gateway WebSocket ($connect route)
  → Lambda (location ingest, batched per connection)
  → ElastiCache Redis GEOADD (sync, < 1ms)
  → Kinesis Data Streams (async firehose for persistence)
  → S3 (cold storage for ML training / analytics)
```

**Read Path (GEOSEARCH for matching):**
```
Ride Matching Service (EKS pod)
  → Redis GEOSEARCH (FROMLONLAT, BY RADIUS 500m, ASC, COUNT 10)
  → Returns top 10 nearest available drivers
  → < 2ms p99 latency per query
```

### Shard Sizing

```
Per shard (cache.r6g.2xlarge):
  Memory: 52.5 GB
  Network: up to 10 Gbps
  Estimated drivers per shard: ~500,000
  Total shards needed: 10M / 500K = 20 shards globally

  Write throughput per shard: 2M / 20 = 100,000 writes/sec
  → Well within Redis cluster limits (~150K ops/sec per shard)
```

### Persistence & Failover

- RDB snapshots every 60 seconds (point-in-time recovery)
- AOF with `appendfsync everysec` (max 1s data loss)
- Multi-AZ with automatic failover (< 30s promotion time)
- ElastiCache Global Datastore for cross-region replication

### Adaptive Update Frequency

```
if driver.speed > 60 km/h:    update_interval = 3s   # highway
elif driver.speed > 20 km/h:  update_interval = 5s   # city (baseline)
else:                         update_interval = 10s  # stopped/idle

# During surge events:
if region.surge_multiplier > 2.0: update_interval = 3s

# Reduces baseline load by ~30% during off-peak hours
```

---

## Pattern B: Distributed Mutual Exclusion Locks with Mandatory TTL

> **Hello Interview:** "Great Solution: Distributed Lock with TTL" — Use Redis SET NX PX for atomic lock acquisition with auto-expiry.

### Problem
Multiple ride requests could match the same driver simultaneously. Need strict 1:1 mutual exclusion with automatic release after 10 seconds.

### AWS Solution: Amazon ElastiCache for Redis (Dedicated Lock Cluster)

### Lock Operations

```
Lock Namespace: "lock:driver:{driverId}"

ATOMIC ACQUISITION:
  SET lock:driver:driver_001 ride_abc123 NX PX 10000

  NX → Only set if key does NOT exist (atomic check + set)
  PX → TTL in milliseconds (10000ms = 10s)
  Returns "OK" if acquired, nil if already locked

LOCK RELEASE (on accept/decline):
  EVAL (Lua script for atomic check-and-delete)
  if redis.call("get", KEYS[1]) == ARGV[1] then
      return redis.call("del", KEYS[1])
  else
      return 0
  end
  -- KEYS[1] = lock:driver:driver_001
  -- ARGV[1] = ride_abc123 (lock value = ride ID)

TTL AUTO-EXPIRY (on no response):
  Key auto-expires after 10,000ms if not explicitly released
  → Driver becomes available again for matching
  → Step Functions workflow detects timeout, moves to next
```

### Lock Acquisition Flow

```
Match Worker (EKS Pod)
  │
  ├── 1. GEOSEARCH → [driver_001, driver_002, driver_003, ...]
  │
  ├── 2. For each driver in ranked list:
  │      ├── SET lock:driver:driver_001 ride_abc123 NX PX 10000
  │      │   → "OK" (acquired) → notify driver_001
  │      │   → nil (locked) → skip to driver_002
  │      │
  │      └── If acquired:
  │           ├── SNS → APNs/FCM push notification
  │           ├── Start Step Functions 10s timer
  │           └── Wait for accept/decline/timeout
  │
  ├── 3. On accept: EVAL (Lua DEL) → release lock → update DynamoDB
  ├── 4. On decline: EVAL (Lua DEL) → release early → next driver
  └── 5. On 10s timeout: TTL auto-expires → Step Functions → next driver
```

### Why a Separate Redis Cluster?

| Concern | Geospatial Cluster | Lock Cluster |
|---|---|---|
| Workload | Write-heavy (2M TPS) | Mixed read/write (33K TPS) |
| Data type | Sorted Sets (GEO) | String keys with TTL |
| Failure impact | Stale location (recoverable) | Double-assignment (critical) |
| Scaling | Shard by geohash region | Shard by driver ID hash |

Isolating locks ensures geospatial cluster maintenance **cannot** cause lock corruption.

### Lock Cluster Sizing

```
Concurrent locks (worst case): 33,333 req/sec × 10s = ~333,333 active locks
Per lock: ~100 bytes → Total memory: ~33 MB (trivially small)

Cluster: 3 shards × cache.r6g.large (1 primary + 1 replica per shard)
  → ~450K ops/sec throughput (well above 33K TPS)
```

---

## Pattern C: Event Queues with Dynamic Scaling & Microservice Decoupling

> **Hello Interview:** "Great Solution: Queue with Dynamic Scaling" — Use Kafka with horizontally scaling consumers.

### Problem
Ride requests arrive in bursts during surge. Direct synchronous matching causes cascading failures. Need decoupled, horizontally scalable queue-based processing.

### AWS Solution: Amazon MSK (Kafka) + EKS Consumer Auto-Scaling

### Topic Architecture

```
AMAZON MSK — KAFKA CLUSTER (Multi-AZ, Geo-Partitioned Topics)

Topic: "ride-requests"
┌──────────────────────────────────────────────────────────┐
│ Partition 0: us-east-1_sf_bay     ─┐                    │
│ Partition 1: us-east-1_nyc         │ Geographic          │
│ Partition 2: us-east-2_chicago     │ partitioning        │
│ Partition 3: eu-west-1_london      │ → workers in same   │
│ Partition 4: eu-west-1_paris       │   region as Redis   │
│ Partition 5: ap-south-1_mumbai     │   geospatial shard  │
│ Partition 6: ap-southeast-1_sing   │                     │
│ Partition 7: sa-east-1_sao_paulo   ─┘                    │
│ Replication Factor: 3 (across 3 AZs)                    │
│ Min ISR: 2                                               │
└──────────────────────────────────────────────────────────┘

Topic: "trip-lifecycle"
┌──────────────────────────────────────────────────────────┐
│ Same geographic partitioning                             │
│ Events: ride_created, driver_notified, driver_accepted,  │
│         driver_declined, pickup_started, trip_completed, │
│         trip_cancelled, fare_charged                     │
│ Retention: 7 days (audit trail + replay)                 │
└──────────────────────────────────────────────────────────┘

Topic: "driver-location-events"
┌──────────────────────────────────────────────────────────┐
│ Partitions: By region (same as geospatial shards)        │
│ Events: location_update, driver_online, driver_offline   │
│ Retention: 24 hours (high volume, short retention)       │
│ → Consumed by Kinesis Firehose → S3 for ML/analytics     │
└──────────────────────────────────────────────────────────┘
```

### Consumer Architecture (EKS + KEDA Auto-Scaling)

```
MSK Topic: "ride-requests"
     │
     ▼
Consumer Group: "match-workers"
     │
┌────┴────┬────────┬────────┬────────┐
▼         ▼        ▼        ▼        ▼
EKS Pod   EKS Pod  EKS Pod  EKS Pod  EKS Pod
match-w   match-w  match-w  match-w  match-w
(P-0)     (P-1)    (P-2)    (P-3)    (P-N)
│         │        │        │        │
▼         ▼        ▼        ▼        ▼
Redis     Redis    Redis    Redis    Redis
GEO       GEO      GEO      GEO      GEO
(Shard0)  (Shard1) (Shard2) (Shard3) (ShardN)
│         │        │        │        │
▼         ▼        ▼        ▼        ▼
Redis     Redis    Redis    Redis    Redis
Lock      Lock     Lock     Lock     Lock
(LockC0)  (LockC1) (LockC2) (LockC3) (LockCN)
│         │        │        │        │
▼         ▼        ▼        ▼        ▼
SNS       SNS      SNS      SNS      SNS
(APNs/FCM)

Auto-Scaling: KEDA (Kubernetes Event-Driven Autoscaling)
┌──────────────────────────────────────────────────┐
│ Trigger: Kafka lag (messages in partition)       │
│ Min: 1 pod per partition                         │
│ Scale up: +1 pod per 1000 messages lag           │
│ Max: 10 pods per partition                       │
│ Scale down: -1 pod if lag < 100 for 5 min        │
│ Cooldown: 30 seconds                             │
└──────────────────────────────────────────────────┘
```

### Offset Tracking & Crash Recovery

```
1. Each EKS pod commits offsets to Kafka __consumer_offsets
   after processing each message

2. If a pod crashes:
   → Kubernetes reschedules pod on healthy node
   → Pod rejoins consumer group
   → Kafka triggers rebalance (reassign partitions)
   → Pod resumes from last committed offset
   → NO messages lost

3. Processing guarantee: At-least-once
   → Match workers must be idempotent
   → Check DynamoDB ride status before processing
   → If ride already matched, skip (idempotent)

4. Dead Letter Queue (SQS DLQ):
   → If processing fails 3 times → route to SQS DLQ
   → Lambda alarm → CloudWatch alert → ops review
```

### MSK Cluster Sizing

```
Broker: kafka.m5.24xlarge (96 vCPU, 384 GB RAM, 2 TB EBS)
Brokers per AZ: 2, AZs: 3, Total brokers: 6

Partitions: 20 regions × 4 partitions = 80
Per-partition load at peak: ~416 req/sec
Kafka throughput per broker: ~200K msg/sec
Total cluster: ~1.2M msg/sec (well above 33K TPS)

Retention:
  ride-requests: 24 hours
  trip-lifecycle: 7 days
  driver-location-events: 24 hours
```

---

## Pattern D: Multi-Step Durable Execution for Long-Running Tasks

> **Hello Interview:** "Great Solution: Durable Execution" — Use Temporal or Step Functions for multi-step driver lifecycle with persistent state.

### Problem
Ride-matching is a multi-step, human-in-the-loop process:
1. Send request to driver → 2. Wait 10s → 3. Accept? Complete : Next driver → 4. Repeat

If a container crashes mid-workflow, state must be recoverable.

### AWS Solution: AWS Step Functions (Standard Workflow)

### State Machine

```
STEP FUNCTIONS — RIDE MATCHING STATE MACHINE (Standard Workflow)

┌──────────────┐
│ Ride Request │
│  Received    │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────────┐
│ GEOSEARCH: Find Top 10 Nearest Drivers       │
│ (Lambda → ElastiCache Redis GEOSEARCH)       │
└────────────────────┬─────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│ ITERATE OVER DRIVER LIST (Sequential)        │
│ ┌──────────────────────────────────────────┐ │
│ │ For each driver[i]:                      │ │
│ │                                          │ │
│ │  ┌─────────────┐                         │ │
│ │  │ Acquire Lock│ SET NX PX 10000        │ │
│ │  │ (Redis)     │ → nil? skip to next    │ │
│ │  └──────┬──────┘                         │ │
│ │         │ acquired                        │ │
│ │         ▼                                │ │
│ │  ┌─────────────┐                         │ │
│ │  │ Send Push   │ SNS → APNs/FCM         │ │
│ │  │ Notification│                         │ │
│ │  └──────┬──────┘                         │ │
│ │         │                                │ │
│ │         ▼                                │ │
│ │  ┌───────────────────────────┐           │ │
│ │  │ WAIT FOR RESPONSE (10s)   │           │ │
│ │  │ ┌─────────┐ ┌──────────┐  │           │ │
│ │  │ │ ACCEPT  │ │ TIMEOUT/ │  │           │ │
│ │  │ │ (PATCH  │ │ DECLINE  │  │           │ │
│ │  │ │ /rides) │ │          │  │           │ │
│ │  │ └────┬────┘ └────┬─────┘  │           │ │
│ │  └──────┼───────────┼────────┘           │ │
│ │     ┌───┘           └───┐                │ │
│ │     ▼                   ▼                │ │
│ │  Release Lock      Release Lock           │ │
│ │  (Lua DEL)         (Lua DEL)              │ │
│ │  → MATCHED         → next driver[i+1]    │ │
│ └──────────────────────────────────────────┘ │
└──────────────────────┬───────────────────────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
     ┌──────────────┐  ┌───────────────────────┐
     │  MATCHED     │  │  ALL DRIVERS EXHAUSTED│
     │  Update Ride │  │  Update Ride →        │
     │  → "accepted"│  │  "no_driver_available"│
     │  Notify rider│  │  Notify rider         │
     └──────────────┘  └───────────────────────┘
```

### Durability Guarantee

- Step Functions stores execution state in AWS-managed storage (replicated across 3 AZs)
- If any Lambda/EKS pod crashes, Step Functions auto-retries from last completed step
- 10s wait is a native "Wait" state (no compute cost during wait — no pod needed)
- Max execution: 60s (6 drivers × 10s each)
- Execution history available for 90 days in CloudWatch

### Temporal Alternative (EKS)

```go
func RideMatchingWorkflow(ctx workflow.Context, req RideRequest) error {
    drivers := GEOSearch(ctx, req.Pickup)

    for i, driver := range drivers {
        acquired := AcquireLock(ctx, driver.ID, req.ID)
        if !acquired { continue }

        SendPushNotification(ctx, driver.ID, req)

        ctxTimeout := workflow.WithTimeout(ctx, 10*time.Second)
        var response DriverResponse
        err := workflow.ExecuteActivity(ctxTimeout,
            WaitForDriverResponse, req.ID, driver.ID,
            &response).Get(ctx, &response)

        ReleaseLock(ctx, driver.ID, req.ID)

        if err == nil && response.Accepted {
            UpdateRideStatus(ctx, req.ID, "accepted")
            NotifyRider(ctx, req.RiderID, driver)
            return nil
        }
    }

    UpdateRideStatus(ctx, req.ID, "no_driver")
    NotifyRiderNoDriver(ctx, req.RiderID)
    return errors.New("no available drivers")
}
```

### Step Functions vs Temporal

| Factor | Step Functions | Temporal on EKS |
|---|---|---|
| Ops overhead | Zero (fully managed) | High (self-hosted) |
| Cost at scale | $0.025/1K state transitions | EKS compute (fixed) |
| 10s wait cost | Free (Wait state) | Worker pod running |
| Language | ASL (JSON) | Go, Java, Python, TS |
| Testing | Limited (step CLI) | Excellent (test framework) |
| Recommendation | **Default** — lower ops | If team has Temporal expertise |
