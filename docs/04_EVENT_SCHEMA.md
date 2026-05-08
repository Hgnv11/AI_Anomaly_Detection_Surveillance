# EVENT SCHEMA

## 1. Đối tượng Event hợp nhất

Mọi phát hiện, alert và sự xuất hiện của hệ thống đều được biểu thị dưới dạng **Event**. Đây là hợp đồng dữ liệu cốt lõi chảy qua toàn bộ hệ thống - từ AI worker đến database đến WebSocket đến frontend.

### Đế Event Schema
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
### Quy ước ID Event

```
evt_{YYYYMMDD}_{HHmmss}_{camera}_{sequence}
```
Ví dụ: `evt_20260507_143052_cam01_001`

---

## 2. Các loại Event

### 2.1 Phát hiện Event

Xuất bản mọi frame với kết quả phát hiện.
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
### 2.2 Bất thường Event

Được tạo khi anomaly engine đạt điểm trên ngưỡng.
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

Được tạo khi một khuôn mặt được xác định hoặc một khuôn mặt mới chưa biết xuất hiện.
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
### 2.4 Hành động Event

Được tạo khi phân loại hành động thay đổi đối với track.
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
### 2.5 Trạng thái Camera Event

Được tạo khi thay đổi trạng thái camera.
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

Cảnh báo là một tập hợp con các sự kiện đòi hỏi sự chú ý của người vận hành. Họ có vòng đời riêng của họ.

### Đối tượng Alert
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
### Mức độ nghiêm trọng của Alert

| Cấp độ | Phạm vi điểm | Màu sắc | Âm thanh | Ví dụ |
|---|---|---|---|---|
| `low` | 29-10 | Màu xanh | Không có | Phát hiện lảng vảng |
| `medium` | 30-49 | Vàng | Chuông nhẹ | Đã phát hiện người lạ |
| `high` | 50-69 | Cam | Âm Alert | Không biết vào ban đêm, chạy |
| `critical` | 70-100 | Đỏ | Báo động | Chiến đấu, ngã, vũ khí |

### Vòng đời trạng thái Alert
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

## 4. Tin nhắn WebSocket Schema

Tất cả các tin nhắn WebSocket đều theo phong bì này:
```json
{
  "type": "frame | alert | event | stats | camera_status",
  "channel": "camera:1:frame",
  "timestamp": "2026-05-07T14:30:52.123Z",
  "payload": { }
}
```
### 4.1 Tin nhắn khung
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
### 4.2 Tin nhắn Alert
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
### Thông báo thống kê 4.3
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
### 4.4 Thông báo trạng thái Camera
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

### Phát lại đối tượng Clip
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

## 6. Vòng đời của Event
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
### Chính sách lưu giữ Event

| Loại Event | Giữ chân | Cơ sở lý luận |
|---|---|---|
| Sự kiện phát hiện | 24 giờ | Âm lượng lớn, chỉ để hiển thị thời gian thực |
| Sự kiện bất thường | 30 ngày | Quan trọng để phân tích |
| Cảnh báo | 90 ngày | Bằng chứng pháp lý/tuân thủ |
| Phát lại clip | 7 ngày | Hạn chế lưu trữ |
| Ảnh chụp nhanh khuôn mặt | 30 ngày | Gắn liền với các sự kiện bất thường |

### Quy tắc chống trùng lặp

| Kịch bản | Quy tắc |
|---|---|
| Cùng track, cùng loại dị thường, trong vòng 30 giây | Loại bỏ trùng lặp alert |
| Cùng một khuôn mặt không xác định, trong vòng 60s | Đơn "không xác định được phát hiện" event |
| Camera kết nối lại trong vòng 10 giây | Không tạo alert "ngoại tuyến" |
