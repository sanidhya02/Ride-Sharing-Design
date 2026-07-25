# 2. Product Discovery & Engineering Blueprint Integration

> **Reference:** [Hello Interview Uber System Design Guide](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber)

## 2.1 Problem Statement & Persona → SLA Mapping

### Passenger (Rider)

| Pain Point | Root Cause | SLA Constraint | AWS Enforcement |
|---|---|---|---|
| Route cancellation after long wait | Matching timeout too long or silent failure | < 60s match-or-fail | Step Functions 10s × max 6 retries |
| Surge pricing opacity | Fare calc latency during peak | < 2s fare estimate | DynamoDB DAX cache + Route 53 latency routing |
| Driver no-show after acceptance | Driver accepts but doesn't move | 30s no-movement → auto-cancel | EventBridge timer → Lambda re-match |

### Driver

| Pain Point | Root Cause | SLA Constraint | AWS Enforcement |
|---|---|---|---|
| Dead mileage (driving empty) | Poor proximity matching | < 500m radius initial search | Redis GEOSEARCH radius + geohash precision |
| Lost connection during ride | Mobile network drops | 15s reconnect grace | WebSocket reconnection via API Gateway + SQS DLQ |
| Multiple ride requests simultaneously | Race condition in matching | 1:1 strict mutual exclusion | Redis `SET NX PX 10000` atomic lock |
| Unclear pickup location | Imprecise geospatial data | 10m accuracy threshold | GPS batching + adaptive update frequency |

## 2.2 Functional PRD → Microservice Capability Trace

| User Journey | API Endpoint | Microservice | AWS Compute | AWS Data Store |
|---|---|---|---|---|
| Fare Estimation | `POST /fare` | Fare Service | EKS (Go) + Lambda | DynamoDB + DAX cache |
| Active Dispatch Matching | `POST /rides` | Ride Service → Matching Service | EKS (Go) + MSK consumers | Redis GEO + Redis Lock + DynamoDB |
| Real-time GPS Telemetry | `POST /drivers/location` (WS) | Location Service | API Gateway WS → Lambda | ElastiCache Redis (Sorted Sets) |
| Driver Accept/Decline | `PATCH /rides/:rideId` | Ride Service | EKS (Go) | DynamoDB + Redis lock release |
| Trip Progress Tracking | WebSocket stream | Location Service → Trip Tracking | API Gateway WS → Kinesis | Kinesis → S3 + DynamoDB |
| Post-Trip Rating | `POST /rides/:rideId/rate` | Rating Service | Lambda | DynamoDB |

## 2.3 Frontend-to-Backend Interface: Streaming Data Contracts

### Rider Client → Backend

```
Rider Client (iOS/Android/Web)
  ├── Map View (driver pins)     → WebSocket (location subscription)
  ├── Fare Input (pickup, dest)  → REST API (POST /fare)
  └── Ride Status Panel          → WebSocket (ride status push)
```

### Driver Client → Backend

```
Driver Client (iOS/Android)
  ├── GPS Update (every 5s)      → WebSocket (location update frame)
  ├── Ride Request Alert         → SNS Push (APNs/FCM)
  └── Navigation                 → Deeplink (Google Maps / Apple Maps)
```

### Wire Format: Driver Location Update (WebSocket frame)

```json
{
  "action": "updateLocation",
  "data": {
    "lat": 37.7749,
    "long": -122.4194,
    "heading": 145.5,
    "speed": 12.3,
    "timestamp": 1753574400000,
    "accuracy": 8.5
  }
}
```

### Wire Format: Ride Status Push (WebSocket → Rider)

```json
{
  "event": "ride_status_update",
  "data": {
    "rideId": "ride_abc123",
    "status": "driver_assigned",
    "driver": {
      "name": "John D.",
      "rating": 4.92,
      "vehicle": "Toyota Camry",
      "plate": "XYZ-7890",
      "lat": 37.7749,
      "long": -122.4194,
      "eta_seconds": 180
    },
    "timestamp": 1753574405000
  }
}
```

### Wire Format: Ride Match Request (Internal: Ride Service → MSK)

```json
{
  "rideId": "ride_abc123",
  "fareId": "fare_xyz789",
  "pickup": { "lat": 37.7749, "long": -122.4194 },
  "destination": { "lat": 37.7849, "long": -122.4094 },
  "riderId": "rider_001",
  "rideCategory": "X",
  "estimatedFare": 18.50,
  "timestamp": 1753574400000,
  "region": "us-west-2_sf_bay"
}
```
