# API SPECIFICATION

## 1. Overview

| Property | Value |
|---|---|
| Base URL | `http://localhost:8000/api` |
| Protocol | REST (JSON) + WebSocket |
| Authentication | JWT Bearer Token (OPTIONAL for thesis) |
| Content-Type | `application/json` |
| Date Format | ISO 8601 (`2026-05-07T14:30:52.123Z`) |

### Standard Response Envelope

**Success:**
```json
{
  "status": "success",
  "data": { },
  "message": null
}
```

**Error:**
```json
{
  "status": "error",
  "data": null,
  "message": "Camera not found",
  "detail": "No camera with id=99 exists"
}
```

**Paginated:**
```json
{
  "status": "success",
  "data": [ ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8,
    "has_next": true,
    "has_prev": false
  }
}
```

### Standard Status Codes

| Code | Usage |
|---|---|
| 200 | Successful GET, PUT, PATCH |
| 201 | Successful POST (resource created) |
| 204 | Successful DELETE (no content) |
| 400 | Bad request / validation error |
| 404 | Resource not found |
| 409 | Conflict (duplicate resource) |
| 422 | Unprocessable entity (Pydantic validation) |
| 500 | Internal server error |

---

## 2. Camera APIs

### 2.1 List Cameras

```
GET /api/cameras
```

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `status` | string | — | Filter by status (online/offline) |
| `is_active` | boolean | — | Filter active cameras |

**Response 200:**
```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "name": "Camera 1 - Entrance",
      "rtsp_url": null,
      "source_type": "webcam",
      "source_index": 0,
      "status": "online",
      "location": "Main entrance",
      "is_active": true,
      "config": {
        "resolution": [1280, 720],
        "target_fps": 15
      },
      "created_at": "2026-05-07T10:00:00Z",
      "updated_at": "2026-05-07T10:00:00Z"
    }
  ]
}
```

### 2.2 Get Camera

```
GET /api/cameras/{id}
```

**Response 200:** Single camera object.  
**Response 404:** Camera not found.

### 2.3 Create Camera

```
POST /api/cameras
```

**Request Body:**
```json
{
  "name": "Camera 3 - Parking",
  "source_type": "rtsp",
  "rtsp_url": "rtsp://192.168.1.100:554/stream1",
  "location": "Parking lot B",
  "config": {
    "resolution": [1920, 1080],
    "target_fps": 15,
    "detection_confidence": 0.5
  }
}
```

**Response 201:** Created camera object.

### 2.4 Update Camera

```
PUT /api/cameras/{id}
```

**Request Body:** Same as create (partial updates supported).  
**Response 200:** Updated camera object.

### 2.5 Delete Camera

```
DELETE /api/cameras/{id}
```

**Response 204:** No content.

### 2.6 Camera Actions

```
POST /api/cameras/{id}/start
POST /api/cameras/{id}/stop
POST /api/cameras/{id}/restart
```

**Response 200:**
```json
{
  "status": "success",
  "data": { "camera_id": 1, "action": "started" }
}
```

---

## 3. Event APIs

### 3.1 List Events

```
GET /api/events
```

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int | 1 | Page number |
| `per_page` | int | 20 | Items per page (max 100) |
| `camera_id` | int | — | Filter by camera |
| `event_type` | string | — | Filter by type |
| `severity` | string | — | Filter by severity |
| `start_date` | datetime | — | Events after this time |
| `end_date` | datetime | — | Events before this time |
| `min_score` | float | — | Minimum anomaly score |
| `sort` | string | `-timestamp` | Sort field (prefix `-` for desc) |

**Response 200:**
```json
{
  "status": "success",
  "data": [
    {
      "id": "evt_20260507_143052_cam01_002",
      "camera_id": 1,
      "camera_name": "Camera 1 - Entrance",
      "event_type": "anomaly",
      "anomaly_score": 75.0,
      "severity": "high",
      "data": {
        "triggered_rules": ["R001", "R005"],
        "description": "Unknown person detected during nighttime"
      },
      "snapshot_path": "/storage/snapshots/evt_20260507_143052.jpg",
      "timestamp": "2026-05-07T14:30:52.123Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8,
    "has_next": true,
    "has_prev": false
  }
}
```

### 3.2 Get Event Detail

```
GET /api/events/{id}
```

**Response 200:** Full event object with involved persons.

```json
{
  "status": "success",
  "data": {
    "id": "evt_20260507_143052_cam01_002",
    "camera_id": 1,
    "camera_name": "Camera 1 - Entrance",
    "event_type": "anomaly",
    "anomaly_score": 75.0,
    "severity": "high",
    "data": { },
    "snapshot_path": "/storage/snapshots/evt_20260507_143052.jpg",
    "timestamp": "2026-05-07T14:30:52.123Z",
    "involved_persons": [
      {
        "track_id": 15,
        "person_id": null,
        "person_name": "Unknown",
        "is_known": false,
        "action_label": "running",
        "action_confidence": 0.82
      }
    ],
    "alert": {
      "alert_id": "alt_20260507_143052_001",
      "status": "active",
      "severity": "high"
    }
  }
}
```

### 3.3 Get Event Statistics

```
GET /api/events/stats
```

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `period` | string | `today` | `today`, `week`, `month` |
| `camera_id` | int | — | Filter by camera |

**Response 200:**
```json
{
  "status": "success",
  "data": {
    "period": "today",
    "total_events": 1250,
    "by_type": {
      "detection": 1100,
      "anomaly": 120,
      "face_recognized": 25,
      "action_detected": 5
    },
    "by_severity": {
      "critical": 2,
      "high": 8,
      "medium": 45,
      "low": 65
    },
    "hourly_distribution": [
      { "hour": 0, "count": 12 },
      { "hour": 1, "count": 8 }
    ]
  }
}
```

---

## 4. Alert APIs

### 4.1 List Alerts

```
GET /api/alerts
```

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int | 1 | Page number |
| `per_page` | int | 20 | Items per page |
| `status` | string | — | `active`, `acknowledged`, `resolved` |
| `severity` | string | — | `low`, `medium`, `high`, `critical` |
| `camera_id` | int | — | Filter by camera |
| `start_date` | datetime | — | Alerts after this time |
| `end_date` | datetime | — | Alerts before this time |

**Response 200:** Paginated alert list.

### 4.2 Get Alert Detail

```
GET /api/alerts/{id}
```

**Response 200:**
```json
{
  "status": "success",
  "data": {
    "id": "alt_20260507_143052_001",
    "event_id": "evt_20260507_143052_cam01_002",
    "camera_id": 1,
    "camera_name": "Camera 1 - Entrance",
    "severity": "critical",
    "status": "active",
    "title": "Fighting Detected",
    "description": "Aggressive physical contact detected between 2 persons",
    "anomaly_score": 85.0,
    "triggered_rules": ["R002"],
    "snapshot_url": "/storage/snapshots/alt_20260507_143052_001.jpg",
    "replay_clip_url": "/storage/clips/alt_20260507_143052_001.mp4",
    "created_at": "2026-05-07T14:30:52.123Z",
    "acknowledged_at": null,
    "resolved_at": null,
    "involved_persons": [
      {
        "track_id": 12,
        "person_name": "Unknown",
        "is_known": false,
        "action_label": "fighting"
      }
    ]
  }
}
```

### 4.3 Acknowledge Alert

```
PATCH /api/alerts/{id}/acknowledge
```

**Request Body:**
```json
{
  "acknowledged_by": "admin"
}
```

**Response 200:**
```json
{
  "status": "success",
  "data": {
    "id": "alt_20260507_143052_001",
    "status": "acknowledged",
    "acknowledged_at": "2026-05-07T14:35:00.000Z",
    "acknowledged_by": "admin"
  }
}
```

### 4.4 Resolve Alert

```
PATCH /api/alerts/{id}/resolve
```

**Response 200:** Updated alert with `status: "resolved"`.

### 4.5 Get Active Alert Count

```
GET /api/alerts/count
```

**Response 200:**
```json
{
  "status": "success",
  "data": {
    "active": 3,
    "acknowledged": 5,
    "total_today": 25,
    "by_severity": {
      "critical": 1,
      "high": 2,
      "medium": 5,
      "low": 17
    }
  }
}
```

---

## 5. Person APIs

### 5.1 List Persons

```
GET /api/persons
```

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `role` | string | — | Filter by role |
| `status` | string | `active` | Filter by status |
| `search` | string | — | Search by name |

**Response 200:** List of person objects.

### 5.2 Get Person

```
GET /api/persons/{id}
```

**Response 200:** Person with embedding count and last seen info.

```json
{
  "status": "success",
  "data": {
    "id": 5,
    "name": "Nguyen Van A",
    "role": "employee",
    "status": "active",
    "image_path": "/storage/persons/5/profile.jpg",
    "embedding_count": 3,
    "last_seen": {
      "camera_id": 1,
      "camera_name": "Camera 1 - Entrance",
      "timestamp": "2026-05-07T14:20:00Z"
    },
    "created_at": "2026-05-01T10:00:00Z"
  }
}
```

### 5.3 Create Person (with Face Enrollment)

```
POST /api/persons
Content-Type: multipart/form-data
```

**Form Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Person name |
| `role` | string | No | `employee`, `security`, `visitor`, `blacklisted` |
| `images` | file[] | Yes | 1-5 face images |

**Response 201:**
```json
{
  "status": "success",
  "data": {
    "id": 6,
    "name": "Le Van C",
    "role": "employee",
    "embedding_count": 3,
    "message": "Successfully enrolled with 3 face embeddings"
  }
}
```

### 5.4 Update Person

```
PUT /api/persons/{id}
```

### 5.5 Delete Person

```
DELETE /api/persons/{id}
```

Deletes person and all associated face embeddings.

### 5.6 Add Face Images

```
POST /api/persons/{id}/faces
Content-Type: multipart/form-data
```

Add additional face images to an existing person.

---

## 6. Replay APIs

### 6.1 List Replay Clips

```
GET /api/replays
```

**Query Parameters:**

| Param | Type | Default | Description |
|---|---|---|---|
| `camera_id` | int | — | Filter by camera |
| `alert_id` | uuid | — | Filter by alert |
| `start_date` | datetime | — | Clips after this time |
| `end_date` | datetime | — | Clips before this time |

### 6.2 Get Replay Clip

```
GET /api/replays/{id}
```

**Response 200:** Clip metadata with download URL.

### 6.3 Download Replay Clip

```
GET /api/replays/{id}/download
```

**Response:** Binary video file (MP4) with `Content-Disposition: attachment`.

### 6.4 Get Replay Clip Thumbnail

```
GET /api/replays/{id}/thumbnail
```

**Response:** JPEG image.

---

## 7. System APIs

### 7.1 Health Check

```
GET /api/health
```

**Response 200:**
```json
{
  "status": "healthy",
  "timestamp": "2026-05-07T14:30:00Z",
  "services": {
    "database": "connected",
    "redis": "connected",
    "ai_worker": "running"
  },
  "uptime_seconds": 3600
}
```

### 7.2 System Stats

```
GET /api/stats/dashboard
```

**Response 200:**
```json
{
  "status": "success",
  "data": {
    "cameras": { "total": 4, "online": 3, "offline": 1 },
    "persons": { "enrolled": 25, "active": 20 },
    "alerts": { "active": 2, "today": 15 },
    "detections": { "today": 1250, "persons_detected": 45 },
    "performance": { "avg_fps": 21.3, "uptime_hours": 12.5 }
  }
}
```

---

## 8. WebSocket Events

### 8.1 Connection

```
WS /ws/dashboard
```

### 8.2 Client → Server Messages

```json
{
  "action": "subscribe",
  "channels": ["camera:1:frame", "alerts", "stats"]
}
```

```json
{
  "action": "unsubscribe",
  "channels": ["camera:1:frame"]
}
```

### 8.3 Server → Client Messages

See [EVENT_SCHEMA.md](./04_EVENT_SCHEMA.md) Section 4 for detailed WebSocket message schemas.

| Event | Channel | Rate |
|---|---|---|
| `frame` | `camera:{id}:frame` | 15 FPS |
| `alert` | `alerts` | Event-driven |
| `stats` | `stats` | Every 2s |
| `camera_status` | `camera:{id}:status` | On change |

---

## 9. Pagination Convention

All list endpoints support cursor-based or offset-based pagination:

```
GET /api/events?page=2&per_page=20
```

**Response headers:**
```
X-Total-Count: 150
X-Total-Pages: 8
```

### Pagination Response Object
```json
{
  "pagination": {
    "page": 2,
    "per_page": 20,
    "total": 150,
    "total_pages": 8,
    "has_next": true,
    "has_prev": true
  }
}
```

---

## 10. Filtering Convention

- **Equality:** `?status=active`
- **Multiple values:** `?severity=high,critical`
- **Range:** `?start_date=2026-05-01&end_date=2026-05-07`
- **Search:** `?search=nguyen` (partial match on name fields)
- **Sort:** `?sort=-created_at` (prefix `-` for descending)
