# IMPLEMENTATION ROADMAP

## 1. Development Phases Overview

```mermaid
gantt
    title AI Surveillance System - Implementation Roadmap
    dateFormat  YYYY-MM-DD
    
    section Phase 1 - Foundation
    Project setup & Docker          :p1a, 2026-05-07, 3d
    FastAPI skeleton + DB           :p1b, after p1a, 4d
    Camera capture system           :p1c, after p1a, 3d
    
    section Phase 2 - Core AI
    YOLO person detection           :p2a, after p1c, 3d
    ByteTrack tracking              :p2b, after p2a, 3d
    Face recognition pipeline       :p2c, after p2b, 5d
    
    section Phase 3 - Intelligence
    Anomaly scoring engine          :p3a, after p2c, 3d
    Replay buffer system            :p3b, after p3a, 3d
    WebSocket real-time alerts      :p3c, after p1b, 4d
    
    section Phase 4 - Frontend
    Dashboard layout                :p4a, after p3c, 3d
    Camera grid + live view         :p4b, after p4a, 4d
    Alert panel + management        :p4c, after p4b, 3d
    Person enrollment UI            :p4d, after p4c, 2d
    
    section Phase 5 - Advanced AI
    Pose estimation                 :p5a, after p3a, 3d
    Action recognition model        :p5b, after p5a, 7d
    Advanced anomaly rules          :p5c, after p5b, 3d
    
    section Phase 6 - Polish
    Multi-camera support            :p6a, after p5c, 4d
    Performance optimization        :p6b, after p6a, 3d
    Testing & documentation         :p6c, after p6b, 5d
    Demo preparation                :p6d, after p6c, 3d
```

---

## 2. Phase Details

### Phase 1 — Foundation (Week 1-2)

**Goal:** Working backend, database, camera capture, Docker stack.

| Task | Priority | Effort | Description |
|---|---|---|---|
| 1.1 Monorepo structure | MUST | 1 day | Create project directories, configs |
| 1.2 Docker Compose | MUST | 1 day | PostgreSQL, Redis, Nginx setup |
| 1.3 FastAPI skeleton | MUST | 2 days | App structure, config, database connection |
| 1.4 Database models | MUST | 2 days | All SQLAlchemy models, Alembic migration |
| 1.5 Camera CRUD API | MUST | 1 day | REST endpoints for camera management |
| 1.6 Camera capture worker | MUST | 2 days | Webcam + RTSP reading, frame loop |
| 1.7 Frame resize + FPS | MUST | 1 day | Performance baseline |

**Deliverable:** System boots with `docker compose up`. API serves camera CRUD. Camera reads frames.

### Phase 2 — Core AI Pipeline (Week 3-4)

**Goal:** Detect persons, track them, recognize faces.

| Task | Priority | Effort | Description |
|---|---|---|---|
| 2.1 YOLO detection module | MUST | 2 days | YOLOv11 person detection with confidence filtering |
| 2.2 Bounding box drawing | MUST | 0.5 day | Annotate frames with detection boxes |
| 2.3 ByteTrack integration | MUST | 2 days | Multi-object tracking with persistent IDs |
| 2.4 Track visualization | MUST | 1 day | Draw track IDs, trajectories on frame |
| 2.5 Face detection (RetinaFace) | MUST | 2 days | Detect faces in person crops |
| 2.6 Face embedding (ArcFace) | MUST | 2 days | Generate 512-d embeddings |
| 2.7 Face matching logic | MUST | 1 day | Cosine similarity, known/unknown classification |
| 2.8 Person enrollment API | MUST | 1 day | Upload images, generate embeddings, store in DB |
| 2.9 Pipeline orchestrator | MUST | 2 days | Coordinate all stages, conditional execution |

**Deliverable:** Live camera feed shows detected persons with bounding boxes, track IDs, and name labels for recognized faces.

### Phase 3 — Intelligence Layer (Week 5-6)

**Goal:** Anomaly detection, alerts, replay, WebSocket.

| Task | Priority | Effort | Description |
|---|---|---|---|
| 3.1 Anomaly rule engine | MUST | 2 days | Rule-based scoring system |
| 3.2 Temporal smoothing | MUST | 1 day | Prevent alert flicker |
| 3.3 Alert creation service | MUST | 1 day | Create alerts from anomaly events |
| 3.4 Event persistence | MUST | 1 day | Store events in PostgreSQL |
| 3.5 Redis pub/sub integration | MUST | 2 days | AI worker → backend communication |
| 3.6 WebSocket server | MUST | 2 days | Real-time push to frontend |
| 3.7 Replay buffer | MUST | 2 days | Circular frame buffer, clip saving |
| 3.8 Alert CRUD API | MUST | 1 day | List, acknowledge, resolve alerts |
| 3.9 Event history API | MUST | 1 day | Paginated event queries |

**Deliverable:** System detects anomalies, generates alerts, saves replay clips, pushes notifications via WebSocket.

### Phase 4 — Frontend Dashboard (Week 7-8)

**Goal:** Usable dashboard with live feeds, alerts, management.

| Task | Priority | Effort | Description |
|---|---|---|---|
| 4.1 React + Vite + Tailwind setup | MUST | 0.5 day | Project init |
| 4.2 Layout (sidebar + topbar) | MUST | 1 day | Application shell |
| 4.3 Dashboard page | MUST | 2 days | Stats cards, camera grid, alert panel |
| 4.4 Camera live player | MUST | 2 days | WebSocket frame rendering |
| 4.5 Alert panel | MUST | 1 day | Real-time alert cards with severity colors |
| 4.6 Alert management page | MUST | 1 day | Full alert history with actions |
| 4.7 Event history page | MUST | 1 day | Searchable event log |
| 4.8 Person enrollment page | MUST | 2 days | Upload faces, manage persons |
| 4.9 Replay player | IMPORTANT | 1 day | Play evidence clips |
| 4.10 Zustand stores | MUST | 1 day | State management for all data |

**Deliverable:** Complete dashboard showing live camera feeds, real-time alerts, event history, person management.

### Phase 5 — Advanced AI (Week 9-11)

**Goal:** Action recognition and advanced anomaly detection.

| Task | Priority | Effort | Description |
|---|---|---|---|
| 5.1 MediaPipe pose estimation | IMPORTANT | 2 days | Extract skeleton keypoints |
| 5.2 Pose visualization | IMPORTANT | 1 day | Draw skeleton overlay |
| 5.3 Collect action dataset | IMPORTANT | 2 days | Gather fight/fall/run/walk clips |
| 5.4 Preprocess dataset | IMPORTANT | 2 days | Extract pose sequences |
| 5.5 Train CNN+LSTM model | IMPORTANT | 3 days | Train action classifier |
| 5.6 Real-time inference | IMPORTANT | 2 days | Integrate into pipeline |
| 5.7 Advanced anomaly rules | IMPORTANT | 1 day | Zone-based, time-based rules |
| 5.8 False positive tuning | IMPORTANT | 1 day | Threshold optimization |

**Deliverable:** System recognizes actions (fight, fall, running) and generates accurate anomaly alerts.

### Phase 6 — Polish & Demo (Week 12-14)

**Goal:** Multi-camera, optimization, testing, thesis preparation.

| Task | Priority | Effort | Description |
|---|---|---|---|
| 6.1 Multi-camera manager | IMPORTANT | 2 days | Concurrent camera processing |
| 6.2 GPU optimization | IMPORTANT | 2 days | FP16, batching, frame skipping |
| 6.3 Memory optimization | IMPORTANT | 1 day | Buffer limits, cleanup |
| 6.4 Backend tests | IMPORTANT | 2 days | API and service tests |
| 6.5 AI pipeline tests | IMPORTANT | 1 day | Unit tests for each module |
| 6.6 FPS benchmarks | MUST | 1 day | Document performance metrics |
| 6.7 System architecture diagram | MUST | 1 day | For thesis paper |
| 6.8 Demo scenarios | MUST | 2 days | Prepare test videos, demo script |
| 6.9 Presentation slides | MUST | 2 days | Thesis defense slides |
| 6.10 Final testing | MUST | 2 days | End-to-end validation |

**Deliverable:** Production-quality system ready for thesis defense.

---

## 3. MVP Scope

### What is the Minimum Viable Product?

The MVP is the smallest set of features that demonstrates the core thesis contribution: **AI-powered anomaly detection in surveillance video**.

```
MVP = Camera Capture + YOLO Detection + ByteTrack Tracking 
    + Face Recognition + Anomaly Alerts + Dashboard
```

### MVP Feature Matrix

| Feature | In MVP? | Justification |
|---|---|---|
| Camera capture (webcam) | ✅ YES | Core input |
| YOLO person detection | ✅ YES | Core AI |
| ByteTrack tracking | ✅ YES | Core AI |
| Face recognition (known/unknown) | ✅ YES | Core differentiator |
| Anomaly rule engine | ✅ YES | Core intelligence |
| Real-time WebSocket alerts | ✅ YES | Core experience |
| Dashboard with live feed | ✅ YES | Core UI |
| Alert panel | ✅ YES | Core output |
| REST API (CRUD) | ✅ YES | Core backend |
| RTSP camera support | ✅ YES | Easy to add |
| Replay clips | ⚠️ PARTIAL | Pre-event only, no player UI |
| Pose estimation | ❌ NO | Add after MVP |
| Action recognition | ❌ NO | Add after MVP |
| Multi-camera | ❌ NO | Add after MVP |
| Heatmap analytics | ❌ NO | Optional feature |
| AI assistant | ❌ NO | Stretch goal |

### MVP Timeline: 6-8 weeks

---

## 4. Optional Features (Post-MVP)

| Feature | Effort | Impact | Priority |
|---|---|---|---|
| Action recognition (fight/fall) | 2 weeks | HIGH — impressive for thesis | P1 |
| Multi-camera support | 1 week | MEDIUM — shows scalability | P2 |
| Replay evidence player | 3 days | MEDIUM — complete evidence system | P2 |
| Heatmap visualization | 3 days | HIGH visual impact | P3 |
| Cross-camera re-identification | 2 weeks | WOW — very advanced | P4 |
| AI security assistant (LLM) | 1 week | WOW — impressive demo | P4 |
| Telegram notifications | 1 day | LOW — easy add-on | P5 |
| Incident report PDF | 2 days | MEDIUM — professional output | P5 |

---

## 5. Thesis Milestones

| Milestone | Target Date | Deliverables |
|---|---|---|
| M1: Foundation complete | Week 2 | Docker stack, API skeleton, camera capture |
| M2: Core AI working | Week 4 | YOLO + tracking + face recognition on live video |
| M3: Intelligence layer | Week 6 | Anomaly detection, alerts, replay clips |
| M4: Dashboard complete | Week 8 | Full UI with live feeds and alert management |
| M5: Advanced AI | Week 11 | Action recognition, advanced anomaly rules |
| M6: Thesis-ready | Week 14 | Testing, documentation, demo preparation |

### Critical Path

```
Camera → YOLO → ByteTrack → Face Recognition → Anomaly Engine → WebSocket → Dashboard
```

**Everything on this path blocks everything downstream.** If face recognition takes 1 extra week, the anomaly engine, alerts, and dashboard all shift by 1 week.

### Risk Mitigation

| Risk | Mitigation |
|---|---|
| GPU not available | Test with CPU mode (lower FPS but functional) |
| Face recognition accuracy too low | Use more enrolled images per person, tune threshold |
| Action recognition training fails | Fall back to rule-based action detection (speed + direction) |
| WebSocket performance issues | Reduce frame rate, compress frames |
| Docker GPU passthrough issues | Run AI worker outside Docker, only DB/Redis in containers |

---

## 6. Definition of Done

A task is "Done" when:

1. ✅ Feature works as described in task document
2. ✅ Code follows coding standards
3. ✅ No regressions in existing features
4. ✅ Key functions have docstrings
5. ✅ Code is committed with proper message
6. ✅ Task marked as `(x)` in stage document
