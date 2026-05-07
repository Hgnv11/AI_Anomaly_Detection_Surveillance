# DATABASE DESIGN

## 1. Entity-Relationship Diagram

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

## 2. Table Definitions

### 2.1 cameras

Stores camera source configuration and status.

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

**Config JSON structure:**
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

### 2.2 events

Stores all detection and anomaly events from the AI pipeline.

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

**Why JSONB for `data`?**  
Event data varies significantly by event type. A rigid schema would require many nullable columns or separate tables per type. JSONB provides flexibility while still supporting indexed queries on specific keys.

### 2.3 alerts

Alerts represent events that require operator attention. They have their own lifecycle.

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

### 2.4 persons

Enrolled known persons for face recognition.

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

### 2.5 face_embeddings

Stores face embedding vectors for each enrolled person. Multiple embeddings per person support different angles/lighting.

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

**Why BYTEA instead of ARRAY?**  
- More compact storage (2048 bytes vs JSON/array overhead)
- Faster read/write for binary embedding data
- Deserialized in application code: `np.frombuffer(row.embedding, dtype=np.float32)`

**Alternative (OPTIONAL): pgvector extension**  
For large-scale deployments, `pgvector` supports native vector similarity search:
```sql
-- With pgvector extension
CREATE TABLE face_embeddings (
    ...
    embedding VECTOR(512) NOT NULL
);
CREATE INDEX ON face_embeddings USING ivfflat (embedding vector_cosine_ops);
```
For thesis scope, in-memory matching is sufficient.

### 2.6 replay_clips

Metadata for saved video clips.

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

### 2.7 event_persons (Junction Table)

Links events to the persons involved.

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

## 3. Relationships Summary

| Relationship | Type | Description |
|---|---|---|
| Camera → Events | One-to-Many | Each camera generates many events |
| Camera → Alerts | One-to-Many | Each camera can trigger many alerts |
| Event → Alert | One-to-One | An anomaly event may escalate to one alert |
| Alert → Replay Clip | One-to-One | Each alert may have one evidence clip |
| Person → Face Embeddings | One-to-Many | Each person has multiple face embeddings |
| Event ↔ Person | Many-to-Many | Via event_persons junction table |

---

## 4. Query Patterns

### 4.1 Get Active Alerts with Camera Info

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

### 4.2 Get Event History with Pagination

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

### 4.3 Get Person Detection History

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

### 4.4 Dashboard Statistics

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

## 5. Data Retention Strategy

### Automatic Cleanup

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

### Implementation

Use a background task or PostgreSQL `pg_cron` extension:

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

## 6. Partitioning Recommendations

For the thesis scope, partitioning is **NOT required**. The expected data volume is manageable with standard indexes.

However, if the system scaled to production with many cameras running 24/7:

### Table Partitioning for Events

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

### Estimated Data Volume (Thesis Demo)

| Table | Estimated Rows/Day | Rows/Month |
|---|---|---|
| events (detection) | ~50,000 (cleaned daily) | N/A |
| events (anomaly) | ~100 | ~3,000 |
| alerts | ~20 | ~600 |
| replay_clips | ~20 | ~600 |
| persons | ~50 total | ~50 total |
| face_embeddings | ~150 total | ~150 total |

This volume is trivially handled by PostgreSQL without partitioning.

---

## 7. Migration Strategy (Alembic)

### Setup

```bash
cd backend
alembic init alembic
```

### First Migration

```bash
alembic revision --autogenerate -m "initial tables"
alembic upgrade head
```

### Migration Workflow

1. Modify SQLAlchemy models
2. Generate migration: `alembic revision --autogenerate -m "description"`
3. Review generated migration file
4. Apply: `alembic upgrade head`
5. Rollback if needed: `alembic downgrade -1`

### Seed Data Script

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
