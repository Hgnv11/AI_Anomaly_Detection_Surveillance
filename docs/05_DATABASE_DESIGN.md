# THIẾT KẾ DATABASE

## 1. Sơ đồ mối quan hệ thực thể
```mermaid
erDiagram
    CAMERAS ||--o{ EVENTS : generates
    CAMERAS ||--o{ ALERTS : triggers
    CAMERAS ||--o{ REPLAY_CLIPS : stores
    EVENTS ||--o| ALERTS : escalates_to
    ALERTS ||--o| REPLAY_CLIPS : has_evidence
    PERSONS ||--o{ FACE_EMBEDDINGS : has
    PERSONS ||--o{ EVENT_PERSONS : involved_in
    EVENTS ||--o{ EVENT_PERSONS : involves

    CAMERAS {
        int id PK
        varchar name
        varchar rtsp_url
        varchar source_type
        varchar status
        json config
        timestamp created_at
        timestamp updated_at
    }

    EVENTS {
        uuid id PK
        int camera_id FK
        varchar event_type
        float anomaly_score
        varchar severity
        json data
        varchar snapshot_path
        timestamp timestamp
        timestamp created_at
    }

    ALERTS {
        uuid id PK
        uuid event_id FK
        int camera_id FK
        varchar severity
        varchar status
        varchar title
        text description
        float anomaly_score
        json triggered_rules
        varchar snapshot_url
        varchar replay_clip_url
        timestamp created_at
        timestamp acknowledged_at
        timestamp resolved_at
        varchar acknowledged_by
    }

    PERSONS {
        int id PK
        varchar name
        varchar role
        varchar status
        varchar image_path
        timestamp created_at
        timestamp updated_at
    }

    FACE_EMBEDDINGS {
        int id PK
        int person_id FK
        bytea embedding
        varchar source_image_path
        float quality_score
        timestamp created_at
    }

    REPLAY_CLIPS {
        uuid id PK
        uuid alert_id FK
        int camera_id FK
        timestamp start_time
        timestamp end_time
        float duration_seconds
        varchar file_path
        int file_size_bytes
        varchar thumbnail_path
        timestamp created_at
    }

    EVENT_PERSONS {
        int id PK
        uuid event_id FK
        int person_id FK
        int track_id
        boolean is_known
        float similarity
        varchar action_label
        float action_confidence
    }
```
---

## 2. Định nghĩa bảng

### máy ảnh 2.1

Lưu trữ cấu hình và trạng thái nguồn camera.
```sql
CREATE TABLE cameras (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    rtsp_url        VARCHAR(500),
    source_type     VARCHAR(20) NOT NULL DEFAULT 'webcam',   -- 'webcam', 'rtsp', 'file'
    source_index    INTEGER DEFAULT 0,                        -- Webcam index (0, 1, ...)
    status          VARCHAR(20) NOT NULL DEFAULT 'offline',   -- 'online', 'offline', 'error', 'reconnecting'
    location        VARCHAR(200),                             -- Physical location description
    config          JSONB DEFAULT '{}',                       -- Resolution, FPS, zones, etc.
    is_active       BOOLEAN NOT NULL DEFAULT true,            -- Enable/disable camera
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_cameras_status ON cameras(status);
CREATE INDEX idx_cameras_active ON cameras(is_active);
```
**Cấu trúc JSON cấu hình:**
```json
{
  "resolution": [1280, 720],
  "target_fps": 15,
  "detection_confidence": 0.5,
  "zones": [
    {
      "name": "entrance",
      "polygon": [[0, 0], [640, 0], [640, 720], [0, 720]],
      "restricted": false
    }
  ]
}
```
### 2.2 sự kiện

Lưu trữ tất cả các sự kiện phát hiện và bất thường từ AI pipeline.
```sql
CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    camera_id       INTEGER NOT NULL REFERENCES cameras(id) ON DELETE CASCADE,
    event_type      VARCHAR(50) NOT NULL,       -- 'detection', 'anomaly', 'face_recognized', 'action_detected', 'camera_status'
    anomaly_score   FLOAT DEFAULT 0.0,
    severity        VARCHAR(20),                -- 'none', 'low', 'medium', 'high', 'critical'
    data            JSONB NOT NULL DEFAULT '{}',
    snapshot_path   VARCHAR(500),
    timestamp       TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes (critical for query performance)
CREATE INDEX idx_events_camera_id ON events(camera_id);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_severity ON events(severity) WHERE severity IS NOT NULL;
CREATE INDEX idx_events_timestamp ON events(timestamp DESC);
CREATE INDEX idx_events_camera_timestamp ON events(camera_id, timestamp DESC);
CREATE INDEX idx_events_anomaly_score ON events(anomaly_score) WHERE anomaly_score > 0;
```
**Tại sao JSONB lại dành cho `data`?**  
Dữ liệu Event thay đổi đáng kể theo loại event. schema cứng nhắc sẽ yêu cầu nhiều cột có thể rỗng hoặc các bảng riêng biệt cho mỗi loại. JSONB cung cấp tính linh hoạt trong khi vẫn hỗ trợ các truy vấn được lập chỉ mục trên các khóa cụ thể.

### 2.3 cảnh báo

Cảnh báo thể hiện các sự kiện đòi hỏi sự chú ý của người vận hành. Họ có vòng đời riêng của họ.
```sql
CREATE TABLE alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID REFERENCES events(id) ON DELETE SET NULL,
    camera_id       INTEGER NOT NULL REFERENCES cameras(id) ON DELETE CASCADE,
    severity        VARCHAR(20) NOT NULL,        -- 'low', 'medium', 'high', 'critical'
    status          VARCHAR(20) NOT NULL DEFAULT 'active',  -- 'active', 'acknowledged', 'resolved', 'auto_resolved'
    title           VARCHAR(200) NOT NULL,
    description     TEXT,
    anomaly_score   FLOAT NOT NULL,
    triggered_rules JSONB DEFAULT '[]',          -- ["R001", "R002"]
    snapshot_url    VARCHAR(500),
    replay_clip_url VARCHAR(500),
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    acknowledged_at TIMESTAMP WITH TIME ZONE,
    resolved_at     TIMESTAMP WITH TIME ZONE,
    acknowledged_by VARCHAR(100)
);

-- Indexes
CREATE INDEX idx_alerts_status ON alerts(status);
CREATE INDEX idx_alerts_severity ON alerts(severity);
CREATE INDEX idx_alerts_camera_id ON alerts(camera_id);
CREATE INDEX idx_alerts_created_at ON alerts(created_at DESC);
CREATE INDEX idx_alerts_active ON alerts(status, severity) WHERE status = 'active';
```
### 2,4 người

Những người được biết đã đăng ký face recognition.
```sql
CREATE TABLE persons (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    role            VARCHAR(50) DEFAULT 'visitor',   -- 'employee', 'security', 'visitor', 'blacklisted'
    status          VARCHAR(20) DEFAULT 'active',    -- 'active', 'inactive'
    image_path      VARCHAR(500),                     -- Primary profile image
    notes           TEXT,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_persons_role ON persons(role);
CREATE INDEX idx_persons_status ON persons(status);
CREATE INDEX idx_persons_name ON persons(name);
```
### 2.5 khuôn mặt_nhúng

Lưu trữ vectơ face embedding cho mỗi người đã đăng ký. Nhiều phần nhúng cho mỗi người hỗ trợ các góc/ánh sáng khác nhau.
```sql
CREATE TABLE face_embeddings (
    id                  SERIAL PRIMARY KEY,
    person_id           INTEGER NOT NULL REFERENCES persons(id) ON DELETE CASCADE,
    embedding           BYTEA NOT NULL,             -- 512-d float32 vector (2048 bytes)
    source_image_path   VARCHAR(500),               -- Original image used to generate embedding
    quality_score       FLOAT DEFAULT 1.0,          -- Face quality when generated
    created_at          TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_face_embeddings_person_id ON face_embeddings(person_id);
```
**Tại sao BYTEA thay vì ARRAY?**  
- Dung lượng lưu trữ nhỏ gọn hơn (2048 byte so với chi phí JSON/mảng)
- Đọc/ghi dữ liệu nhúng nhị phân nhanh hơn
- Deserialized trong mã ứng dụng: `np.frombuffer(row.embedding, dtype=np.float32)`

**Thay thế (TÙY CHỌN): tiện ích mở rộng pgvector**  
Để triển khai quy mô lớn, `pgvector` hỗ trợ tìm kiếm tương tự vectơ gốc:
```sql
-- With pgvector extension
CREATE TABLE face_embeddings (
    ...
    embedding VECTOR(512) NOT NULL
);
CREATE INDEX ON face_embeddings USING ivfflat (embedding vector_cosine_ops);
```
Đối với phạm vi luận án, việc so khớp trong bộ nhớ là đủ.

### 2.6 replay_clips

Siêu dữ liệu cho các video clip đã lưu.
```sql
CREATE TABLE replay_clips (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_id        UUID REFERENCES alerts(id) ON DELETE SET NULL,
    camera_id       INTEGER NOT NULL REFERENCES cameras(id) ON DELETE CASCADE,
    start_time      TIMESTAMP WITH TIME ZONE NOT NULL,
    end_time        TIMESTAMP WITH TIME ZONE NOT NULL,
    duration_seconds FLOAT NOT NULL,
    file_path       VARCHAR(500) NOT NULL,
    file_size_bytes INTEGER,
    thumbnail_path  VARCHAR(500),
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_replay_clips_alert_id ON replay_clips(alert_id);
CREATE INDEX idx_replay_clips_camera_id ON replay_clips(camera_id);
CREATE INDEX idx_replay_clips_created_at ON replay_clips(created_at DESC);
```
### 2,7 sự kiện_persons (Bảng nối)

Liên kết các sự kiện với những người liên quan.
```sql
CREATE TABLE event_persons (
    id                  SERIAL PRIMARY KEY,
    event_id            UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    person_id           INTEGER REFERENCES persons(id) ON DELETE SET NULL,
    track_id            INTEGER NOT NULL,
    is_known            BOOLEAN NOT NULL DEFAULT false,
    similarity          FLOAT DEFAULT 0.0,
    action_label        VARCHAR(50),
    action_confidence   FLOAT,
    bbox                JSONB                       -- [x1, y1, x2, y2]
);

-- Indexes
CREATE INDEX idx_event_persons_event_id ON event_persons(event_id);
CREATE INDEX idx_event_persons_person_id ON event_persons(person_id);
```
---

## 3. Tóm tắt các mối quan hệ

| Mối quan hệ | Loại | Mô tả |
|---|---|---|
| Camera → Sự kiện | Một-nhiều | Mỗi camera tạo ra nhiều sự kiện |
| Camera → Cảnh báo | Một-nhiều | Mỗi camera có thể kích hoạt nhiều cảnh báo |
| Event → Alert | Một-Một | Một event bất thường có thể tăng lên một alert |
| Alert → Phát Lại Clip | Một-Một | Mỗi alert có thể có một clip bằng chứng |
| Người → Nhúng khuôn mặt | Một-nhiều | Mỗi người có nhiều khuôn mặt nhúng |
| Event ↔ Người | Nhiều-nhiều | Qua bảng nối event_persons |

---

## 4. Mẫu truy vấn

### 4.1 Nhận cảnh báo chủ động với thông tin Camera
```sql
SELECT a.*, c.name AS camera_name, c.location
FROM alerts a
JOIN cameras c ON a.camera_id = c.id
WHERE a.status = 'active'
ORDER BY
    CASE a.severity
        WHEN 'critical' THEN 1
        WHEN 'high' THEN 2
        WHEN 'medium' THEN 3
        WHEN 'low' THEN 4
    END,
    a.created_at DESC;
```
### 4.2 Nhận lịch sử Event bằng tính năng phân trang
```sql
SELECT e.*, c.name AS camera_name
FROM events e
JOIN cameras c ON e.camera_id = c.id
WHERE e.event_type = 'anomaly'
  AND e.timestamp >= '2026-05-01'
  AND e.timestamp < '2026-05-08'
ORDER BY e.timestamp DESC
LIMIT 20 OFFSET 0;
```
### 4.3 Lấy lịch sử phát hiện người
```sql
SELECT e.timestamp, e.camera_id, c.name AS camera_name,
       ep.action_label, ep.similarity
FROM event_persons ep
JOIN events e ON ep.event_id = e.id
JOIN cameras c ON e.camera_id = c.id
WHERE ep.person_id = 5
ORDER BY e.timestamp DESC
LIMIT 50;
```
### 4.4 Thống kê Dashboard
```sql
-- Today's alert counts by severity
SELECT severity, COUNT(*) as count
FROM alerts
WHERE created_at >= CURRENT_DATE
GROUP BY severity;

-- Active cameras
SELECT status, COUNT(*) as count
FROM cameras
WHERE is_active = true
GROUP BY status;
```
---

## 5. Chiến lược lưu giữ dữ liệu

### Tự động dọn dẹp
```sql
-- Delete old detection events (daily cron job)
DELETE FROM events
WHERE event_type = 'detection'
  AND created_at < NOW() - INTERVAL '24 hours';

-- Delete old anomaly events
DELETE FROM events
WHERE event_type = 'anomaly'
  AND created_at < NOW() - INTERVAL '30 days';

-- Auto-resolve stale alerts
UPDATE alerts
SET status = 'auto_resolved', resolved_at = NOW()
WHERE status = 'active'
  AND created_at < NOW() - INTERVAL '5 minutes';
```
### Triển khai

Sử dụng tác vụ nền hoặc tiện ích mở rộng PostgreSQL `pg_cron`:
```python
# backend/app/services/cleanup_service.py
async def cleanup_old_data():
    """Run daily to clean up old events and clips."""
    async with get_db() as db:
        # Delete old detection events
        await db.execute(
            text("DELETE FROM events WHERE event_type = 'detection' AND created_at < NOW() - INTERVAL '24 hours'")
        )
        # Delete expired replay clips (also remove files)
        expired_clips = await db.execute(
            text("SELECT file_path FROM replay_clips WHERE created_at < NOW() - INTERVAL '7 days'")
        )
        for clip in expired_clips:
            Path(clip.file_path).unlink(missing_ok=True)
        await db.execute(
            text("DELETE FROM replay_clips WHERE created_at < NOW() - INTERVAL '7 days'")
        )
```
---

## 6. Khuyến nghị phân vùng

Đối với phạm vi luận án, việc phân vùng là **KHÔNG bắt buộc**. Khối lượng dữ liệu dự kiến ​​​​có thể quản lý được bằng các chỉ mục tiêu chuẩn.

Tuy nhiên, nếu hệ thống được mở rộng sang sản xuất với nhiều camera hoạt động 24/7:

### Phân vùng bảng cho sự kiện
```sql
-- Partition events by month
CREATE TABLE events (
    id UUID NOT NULL DEFAULT gen_random_uuid(),
    camera_id INTEGER NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    ...
) PARTITION BY RANGE (timestamp);

CREATE TABLE events_2026_05 PARTITION OF events
    FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE TABLE events_2026_06 PARTITION OF events
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
```
### Khối lượng dữ liệu ước tính (Bản demo luận án)

| Bảng | Hàng ước tính/Ngày | Hàng/Tháng |
|---|---|---|
| sự kiện (phát hiện) | ~50.000 (dọn dẹp hàng ngày) | Không áp dụng |
| sự kiện (bất thường) | ~100 | ~3.000 |
| cảnh báo | ~20 | ~600 |
| phát lại_clips | ~20 | ~600 |
| người | Tổng cộng ~50 | Tổng cộng ~50 |
| face_embeddings | Tổng cộng ~150 | Tổng cộng ~150 |

Khối lượng này được PostgreSQL xử lý một cách tầm thường mà không cần phân vùng.

---

## 7. Chiến lược Migration (Alembic)

### Thiết lập
```bash
cd backend
alembic init alembic
```
### Migration đầu tiên
```bash
alembic revision --autogenerate -m "initial tables"
alembic upgrade head
```
### Quy trình làm việc của Migration

1. Sửa đổi mô hình SQLAlchemy
2. Tạo migration: `alembic revision --autogenerate -m "description"`
3. Xem lại tệp migration đã tạo
4. Đăng ký: `alembic upgrade head`
5. Khôi phục nếu cần: `alembic downgrade -1`

### Tập lệnh Seed Data
```python
# scripts/seed_db.py
"""Seed initial data for development/demo."""

async def seed():
    # Add default cameras
    cameras = [
        Camera(name="Camera 1 - Entrance", source_type="webcam", source_index=0),
        Camera(name="Camera 2 - Hallway", source_type="rtsp", rtsp_url="rtsp://192.168.1.100:554/stream"),
    ]
    
    # Add demo persons
    persons = [
        Person(name="Nguyen Van A", role="employee"),
        Person(name="Tran Thi B", role="security"),
    ]
```
