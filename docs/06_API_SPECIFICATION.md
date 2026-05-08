# THÔNG SỐ KỸ THUẬT API

## 1. Tổng quan

| Bất động sản | Giá trị |
|---|---|
| URL cơ sở | `http://localhost:8000/api` |
| Giao thức | Phần còn lại (JSON) + WebSocket |
| Xác thực | Mã thông báo mang JWT (TÙY CHỌN cho luận án) |
| Loại nội dung | `application/json` |
| Định dạng ngày | ISO 8601 (`2026-05-07T14:30:52.123Z`) |

### Phong bì phản hồi tiêu chuẩn

**Thành công:**
```json
{
  "status": "success",
  "data": { },
  "message": null
}
```
**Lỗi:**
```json
{
  "status": "error",
  "data": null,
  "message": "Camera not found",
  "detail": "No camera with id=99 exists"
}
```
**Đã phân trang:**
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
### Mã trạng thái tiêu chuẩn

| Mã | Cách sử dụng |
|---|---|
| 200 | NHẬN, PUT, PATCH thành công |
| 201 | POST thành công (đã tạo tài nguyên) |
| 204 | XÓA thành công (không có nội dung) |
| 400 | Lỗi yêu cầu/xác thực không hợp lệ |
| 404 | Không tìm thấy tài nguyên |
| 409 | Xung đột (tài nguyên trùng lặp) |
| 422 | Thực thể không thể xử lý (xác thực Pydantic) |
| 500 | Lỗi máy chủ nội bộ |

---

## 2. API Camera

### 2.1 Danh sách Camera

```
GET /api/cameras
```
**Tham số truy vấn:**

| Thông số | Loại | Mặc định | Mô tả |
|---|---|---|---|
| `status` | chuỗi | — | Lọc theo trạng thái (trực tuyến/ngoại tuyến) |
| `is_active` | boolean | — | Lọc camera hoạt động |

**Phản hồi 200:**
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
### 2.2 Nhận Camera

```
GET /api/cameras/{id}
```
**Phản hồi 200:** Đối tượng camera đơn lẻ.  
**Phản hồi 404:** Không tìm thấy Camera.

### 2.3 Tạo Camera

```
POST /api/cameras
```
**Nội dung yêu cầu:**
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
**Phản hồi 201:** Đã tạo đối tượng camera.

### Cập nhật 2.4 Camera

```
PUT /api/cameras/{id}
```
**Nội dung yêu cầu:** Tương tự như tạo (hỗ trợ cập nhật một phần).  
**Phản hồi 200:** Đã cập nhật đối tượng camera.

### 2.5 Xóa Camera

```
DELETE /api/cameras/{id}
```
**Phản hồi 204:** Không có nội dung.

### 2.6 Hành động Camera

```
POST /api/cameras/{id}/start
POST /api/cameras/{id}/stop
POST /api/cameras/{id}/restart
```
**Phản hồi 200:**
```json
{
  "status": "success",
  "data": { "camera_id": 1, "action": "started" }
}
```
---

## 3. API Event

### 3.1 Danh sách sự kiện

```
GET /api/events
```
**Tham số truy vấn:**

| Thông số | Loại | Mặc định | Mô tả |
|---|---|---|---|
| `page` | int | 1 | Số trang |
| `per_page` | int | 20 | Mục trên mỗi trang (tối đa 100) |
| `camera_id` | int | — | Lọc theo camera |
| `event_type` | chuỗi | — | Lọc theo loại |
| `severity` | chuỗi | — | Lọc theo mức độ nghiêm trọng |
| `start_date` | ngày giờ | — | Sự kiện sau thời gian này |
| `end_date` | ngày giờ | — | Sự kiện trước thời điểm này |
| `min_score` | phao | — | Điểm bất thường tối thiểu |
| `sort` | chuỗi | `-timestamp` | Trường sắp xếp (tiền tố `-` cho desc) |

**Phản hồi 200:**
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
### 3.2 Nhận chi tiết Event

```
GET /api/events/{id}
```
**Phản hồi 200:** Đối tượng event đầy đủ có người liên quan.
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
### 3.3 Lấy số liệu thống kê Event

```
GET /api/events/stats
```
**Tham số truy vấn:**

| Thông số | Loại | Mặc định | Mô tả |
|---|---|---|---|
| `period` | chuỗi | `today` | `today`, `week`, `month` |
| `camera_id` | int | — | Lọc theo camera |

**Phản hồi 200:**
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

## 4. API Alert

### 4.1 Cảnh báo danh sách

```
GET /api/alerts
```
**Tham số truy vấn:**

| Thông số | Loại | Mặc định | Mô tả |
|---|---|---|---|
| `page` | int | 1 | Số trang |
| `per_page` | int | 20 | Các mục trên mỗi trang |
| `status` | chuỗi | — | `active`, `acknowledged`, `resolved` |
| `severity` | chuỗi | — | `low`, `medium`, `high`, `critical` |
| `camera_id` | int | — | Lọc theo camera |
| `start_date` | ngày giờ | — | Cảnh báo sau thời gian này |
| `end_date` | ngày giờ | — | Cảnh báo trước thời điểm này |

**Phản hồi 200:** Danh sách alert được phân trang.

### 4.2 Nhận chi tiết Alert

```
GET /api/alerts/{id}
```
**Phản hồi 200:**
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
### 4.3 Xác nhận Alert

```
PATCH /api/alerts/{id}/acknowledge
```
**Nội dung yêu cầu:**
```json
{
  "acknowledged_by": "admin"
}
```
**Phản hồi 200:**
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
### 4.4 Giải quyết Alert

```
PATCH /api/alerts/{id}/resolve
```
**Phản hồi 200:** Đã cập nhật alert với `status: "resolved"`.

### 4.5 Nhận số lượng Alert đang hoạt động

```
GET /api/alerts/count
```
**Phản hồi 200:**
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

## 5. API cá nhân

### 5.1 Danh sách người

```
GET /api/persons
```
**Tham số truy vấn:**

| Thông số | Loại | Mặc định | Mô tả |
|---|---|---|---|
| `role` | chuỗi | — | Lọc theo vai trò |
| `status` | chuỗi | `active` | Lọc theo trạng thái |
| `search` | chuỗi | — | Tìm kiếm theo tên |

**Câu trả lời 200:** Danh sách đối tượng người.

### 5.2 Nhận người

```
GET /api/persons/{id}
```
**Phản hồi 200:** Người có số lần nhúng và thông tin được nhìn thấy lần cuối.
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
### 5.3 Tạo người (có đăng ký khuôn mặt)

```
POST /api/persons
Content-Type: multipart/form-data
```
**Trường biểu mẫu:**

| Lĩnh vực | Loại | Bắt buộc | Mô tả |
|---|---|---|---|
| `name` | chuỗi | Có | Tên người |
| `role` | chuỗi | Không | `employee`, `security`, `visitor`, `blacklisted` |
| `images` | tập tin[] | Có | hình ảnh khuôn mặt 1-5 |

**Trả lời 201:**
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
### 5.4 Cập nhật người

```
PUT /api/persons/{id}
```
### 5.5 Xóa người

```
DELETE /api/persons/{id}
```
Xóa người và tất cả các nhúng khuôn mặt liên quan.

### 5.6 Thêm hình ảnh khuôn mặt

```
POST /api/persons/{id}/faces
Content-Type: multipart/form-data
```
Thêm hình ảnh khuôn mặt bổ sung cho một người hiện có.

---

## 6. API phát lại

### 6.1 Danh sách các Clip phát lại

```
GET /api/replays
```
**Tham số truy vấn:**

| Thông số | Loại | Mặc định | Mô tả |
|---|---|---|---|
| `camera_id` | int | — | Lọc theo camera |
| `alert_id` | uuid | — | Lọc theo alert |
| `start_date` | ngày giờ | — | Clip sau thời gian này |
| `end_date` | ngày giờ | — | Clip trước thời điểm này |

### 6.2 Lấy Clip Phát Lại

```
GET /api/replays/{id}
```
**Phản hồi 200:** Clip siêu dữ liệu có URL tải xuống.

### 6.3 Tải Clip Phát Lại

```
GET /api/replays/{id}/download
```
**Phản hồi:** Tệp video nhị phân (MP4) với `Content-Disposition: attachment`.

### 6.4 Nhận hình thu nhỏ Clip phát lại

```
GET /api/replays/{id}/thumbnail
```
**Phản hồi:** Hình ảnh JPEG.

---

## 7. API hệ thống

### 7.1 Health Check

```
GET /api/health
```
**Phản hồi 200:**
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
### 7.2 Thống kê hệ thống

```
GET /api/stats/dashboard
```
**Phản hồi 200:**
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

## 8. Sự kiện WebSocket

### 8.1 Kết nối

```
WS /ws/dashboard
```
### 8.2 Máy khách → Tin nhắn máy chủ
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
### 8.3 Máy chủ → Tin nhắn máy khách

Xem [EVENT_SCHEMA.md](./04_EVENT_SCHEMA.md) Phần 4 để biết các Schema thông báo WebSocket chi tiết.

| Event | Kênh | Tỷ lệ |
|---|---|---|
| `frame` | `camera:{id}:frame` | 15 FPS |
| `alert` | `alerts` | Điều khiển Event |
| `stats` | `stats` | Cứ sau 2 giây |
| `camera_status` | `camera:{id}:status` | Đang thay đổi |

---

## 9. Quy ước phân trang

Tất cả các điểm cuối của danh sách đều hỗ trợ phân trang dựa trên con trỏ hoặc dựa trên offset:

```
GET /api/events?page=2&per_page=20
```
**Tiêu đề phản hồi:**

```
X-Total-Count: 150
X-Total-Pages: 8
```
### Đối tượng phản hồi phân trang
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

## 10. Quy ước lọc

- **Bình đẳng:** `?status=active`
- **Nhiều giá trị:** `?severity=high,critical`
- **Phạm vi:** `?start_date=2026-05-01&end_date=2026-05-07`
- **Tìm kiếm:** `?search=nguyen` (khớp một phần trên các trường tên)
- **Sắp xếp:** `?sort=-created_at` (tiền tố `-` giảm dần)
