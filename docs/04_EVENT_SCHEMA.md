# EVENT SCHEMA

## 1. Unified Event Object

Every detection, alert, and system occurrence is represented as an **Event**. This is the core data contract that flows through the entire system — from AI worker to database to WebSocket to frontend.

### Base Event Schema

```json
{
  "event_id": "evt_20260507_143052_cam01_001",
  "event_type": "person_detected | face_recognized | action_detected | anomaly_detected | alert_created | camera_status",
  "camera_id": 1,
  "timestamp": "2026-05-07T14:30:52.123Z",
  "data": { },
  "metadata": {
    "pipeline_version": "1.0.0",
    "processing_time_ms": 45.2,
    "frame_number": 12345
  }
}
```

### Event ID Convention

```
evt_{YYYYMMDD}_{HHmmss}_{camera}_{sequence}
```

Example: `evt_20260507_143052_cam01_001`

---

## 2. Event Types

### 2.1 Detection Event

Published every frame with detection results.

```json
{
  "event_id": "evt_20260507_143052_cam01_001",
  "event_type": "detection",
  "camera_id": 1,
  "timestamp": "2026-05-07T14:30:52.123Z",
  "data": {
    "person_count": 3,
    "tracks": [
      {
        "track_id": 12,
        "bbox": [120, 80, 340, 520],
        "confidence": 0.92,
        "is_confirmed": true,
        "velocity": [2.3, 0.1],
        "identity": {
          "person_id": 5,
          "person_name": "Nguyen Van A",
          "is_known": true,
          "similarity": 0.87
        },
        "action": {
          "label": "walking",
          "confidence": 0.95
        }
      },
      {
        "track_id": 15,
        "bbox": [400, 100, 550, 480],
        "confidence": 0.88,
        "is_confirmed": true,
        "velocity": [0.5, 0.0],
        "identity": {
          "person_id": null,
          "person_name": "Unknown",
          "is_known": false,
          "similarity": 0.0
        },
        "action": {
          "label": "standing",
          "confidence": 0.78
        }
      }
    ]
  }
}
```

### 2.2 Anomaly Event

Generated when the anomaly engine scores above threshold.

```json
{
  "event_id": "evt_20260507_143052_cam01_002",
  "event_type": "anomaly",
  "camera_id": 1,
  "timestamp": "2026-05-07T14:30:52.123Z",
  "data": {
    "anomaly_score": 75,
    "severity": "high",
    "triggered_rules": ["R001", "R005"],
    "description": "Unknown person detected during nighttime hours",
    "involved_tracks": [15],
    "context": {
      "unknown_person_count": 1,
      "is_nighttime": true,
      "zone": "entrance"
    }
  }
}
```

### 2.3 Face Recognition Event

Generated when a face is identified or a new unknown face appears.

```json
{
  "event_id": "evt_20260507_143055_cam01_003",
  "event_type": "face_recognized",
  "camera_id": 1,
  "timestamp": "2026-05-07T14:30:55.456Z",
  "data": {
    "track_id": 12,
    "person_id": 5,
    "person_name": "Nguyen Van A",
    "is_known": true,
    "similarity": 0.87,
    "face_bbox": [180, 90, 260, 190],
    "snapshot_path": "storage/snapshots/evt_20260507_143055_cam01_003.jpg"
  }
}
```

### 2.4 Action Event

Generated when action classification changes for a track.

```json
{
  "event_id": "evt_20260507_143100_cam01_004",
  "event_type": "action_detected",
  "camera_id": 1,
  "timestamp": "2026-05-07T14:31:00.789Z",
  "data": {
    "track_id": 15,
    "previous_action": "walking",
    "current_action": "running",
    "confidence": 0.82,
    "duration_seconds": 0.0
  }
}
```

### 2.5 Camera Status Event

Generated on camera state changes.

```json
{
  "event_id": "evt_20260507_143200_cam01_005",
  "event_type": "camera_status",
  "camera_id": 1,
  "timestamp": "2026-05-07T14:32:00.000Z",
  "data": {
    "status": "online | offline | reconnecting | error",
    "fps": 24.5,
    "resolution": [1920, 1080],
    "error_message": null
  }
}
```

---

## 3. Alert Schema

Alerts are a subset of events that require operator attention. They have their own lifecycle.

### Alert Object

```json
{
  "alert_id": "alt_20260507_143052_001",
  "event_id": "evt_20260507_143052_cam01_002",
  "camera_id": 1,
  "severity": "critical",
  "status": "active",
  "title": "Fighting Detected",
  "description": "Aggressive physical contact detected between 2 persons at Camera 1 entrance area",
  "triggered_rules": ["R002"],
  "anomaly_score": 85,
  "created_at": "2026-05-07T14:30:52.123Z",
  "acknowledged_at": null,
  "resolved_at": null,
  "acknowledged_by": null,
  "snapshot_url": "/storage/snapshots/alt_20260507_143052_001.jpg",
  "replay_clip_url": "/storage/clips/alt_20260507_143052_001.mp4",
  "involved_persons": [
    {
      "track_id": 12,
      "person_name": "Unknown",
      "is_known": false
    },
    {
      "track_id": 15,
      "person_name": "Unknown",
      "is_known": false
    }
  ]
}
```

### Alert Severity Levels

| Level | Score Range | Color | Sound | Examples |
|---|---|---|---|---|
| `low` | 10-29 | Blue | None | Loitering detected |
| `medium` | 30-49 | Yellow | Soft chime | Unknown person detected |
| `high` | 50-69 | Orange | Alert tone | Unknown at night, running |
| `critical` | 70-100 | Red | Alarm | Fight, fall, weapon |

### Alert Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> active : Alert created
    active --> acknowledged : Operator clicks "Acknowledge"
    active --> auto_resolved : No anomaly for 5 minutes
    acknowledged --> resolved : Operator clicks "Resolve"
    acknowledged --> escalated : Score increases
    escalated --> acknowledged : Re-acknowledged
    auto_resolved --> [*]
    resolved --> [*]
```

---

## 4. WebSocket Message Schema

All WebSocket messages follow this envelope:

```json
{
  "type": "frame | alert | event | stats | camera_status",
  "channel": "camera:1:frame",
  "timestamp": "2026-05-07T14:30:52.123Z",
  "payload": { }
}
```

### 4.1 Frame Message

```json
{
  "type": "frame",
  "channel": "camera:1:frame",
  "timestamp": "2026-05-07T14:30:52.123Z",
  "payload": {
    "camera_id": 1,
    "frame_data": "<base64-encoded JPEG>",
    "frame_number": 12345,
    "detections_count": 3,
    "fps": 22.5
  }
}
```

### 4.2 Alert Message

```json
{
  "type": "alert",
  "channel": "alerts",
  "timestamp": "2026-05-07T14:30:52.123Z",
  "payload": {
    "alert_id": "alt_20260507_143052_001",
    "camera_id": 1,
    "severity": "critical",
    "title": "Fighting Detected",
    "description": "Aggressive physical contact detected",
    "snapshot_url": "/storage/snapshots/alt_20260507_143052_001.jpg"
  }
}
```

### 4.3 Stats Message

```json
{
  "type": "stats",
  "channel": "stats",
  "timestamp": "2026-05-07T14:30:52.123Z",
  "payload": {
    "cameras": {
      "total": 4,
      "online": 3,
      "offline": 1
    },
    "detections": {
      "total_persons": 12,
      "known_persons": 8,
      "unknown_persons": 4
    },
    "alerts": {
      "active": 2,
      "today_total": 15
    },
    "performance": {
      "avg_fps": 21.3,
      "avg_latency_ms": 48.2
    }
  }
}
```

### 4.4 Camera Status Message

```json
{
  "type": "camera_status",
  "channel": "camera:1:status",
  "timestamp": "2026-05-07T14:32:00.000Z",
  "payload": {
    "camera_id": 1,
    "status": "online",
    "fps": 24.5,
    "resolution": [1920, 1080]
  }
}
```

---

## 5. Replay Schema

### Replay Clip Object

```json
{
  "clip_id": "clip_20260507_143052_001",
  "alert_id": "alt_20260507_143052_001",
  "event_id": "evt_20260507_143052_cam01_002",
  "camera_id": 1,
  "start_time": "2026-05-07T14:30:42.000Z",
  "end_time": "2026-05-07T14:30:57.000Z",
  "duration_seconds": 15.0,
  "file_path": "/storage/clips/clip_20260507_143052_001.mp4",
  "file_size_bytes": 2456789,
  "thumbnail_path": "/storage/clips/clip_20260507_143052_001_thumb.jpg",
  "annotations": {
    "trigger_frame": 150,
    "tracked_persons": [12, 15],
    "anomaly_type": "fighting"
  }
}
```

---

## 6. Event Lifecycle

```mermaid
graph TD
    A[AI Pipeline processes frame] --> B{Detection found?}
    B -->|No| C[Skip]
    B -->|Yes| D[Create Detection Event]
    D --> E{Anomaly score > threshold?}
    E -->|No| F[Store event in DB]
    E -->|Yes| G[Create Anomaly Event]
    G --> H[Create Alert]
    H --> I[Save Replay Clip]
    H --> J[Publish via WebSocket]
    I --> K[Store clip metadata in DB]
    F --> L[Publish to stats channel]
    J --> M[Frontend displays alert]
    M --> N{Operator action?}
    N -->|Acknowledge| O[Update alert status]
    N -->|Ignore| P[Auto-resolve after timeout]
    O --> Q[Resolve]
```

### Event Retention Policy

| Event Type | Retention | Rationale |
|---|---|---|
| Detection events | 24 hours | High volume, only for real-time display |
| Anomaly events | 30 days | Important for analysis |
| Alerts | 90 days | Legal/compliance evidence |
| Replay clips | 7 days | Storage constraint |
| Face snapshots | 30 days | Tied to anomaly events |

### Deduplication Rules

| Scenario | Rule |
|---|---|
| Same track, same anomaly type, within 30s | Suppress duplicate alert |
| Same unknown face, within 60s | Single "unknown detected" event |
| Camera reconnect within 10s | Don't generate "offline" alert |
