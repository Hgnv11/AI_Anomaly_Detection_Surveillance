# PROJECT VISION

## 1. Project Overview

**AI Intelligent Surveillance System** is a real-time, AI-powered video surveillance platform designed to detect, track, recognize, and classify human behavior across multiple camera feeds. The system fuses multiple AI models — object detection, multi-object tracking, face recognition, pose estimation, and action recognition — into a unified anomaly detection engine that generates real-time alerts with evidence replay.

This is a full-stack graduation thesis project built with production-grade engineering practices: React dashboard, FastAPI backend, PostgreSQL persistence, Redis caching, WebSocket real-time communication, and a containerized Docker deployment.

### Key Differentiator

Unlike traditional CCTV systems that require human monitoring, this system autonomously understands *who* is in the frame, *what* they are doing, and *whether* it is anomalous — then alerts operators in real-time with actionable evidence.

---

## 2. Problems Solved

| Problem | How We Solve It |
|---|---|
| Human operators cannot monitor multiple cameras 24/7 | AI pipeline processes all feeds automatically |
| Traditional CCTV only records, does not understand | YOLO + ByteTrack + action recognition provides semantic understanding |
| Unknown intruders go undetected | Face recognition classifies known vs unknown persons |
| Violent incidents are noticed too late | Action recognition detects fights, falls, running in real-time |
| No evidence trail for incidents | Replay buffer captures pre/post event clips automatically |
| Alert fatigue from false positives | Anomaly scoring engine with temporal smoothing reduces noise |
| Lack of centralized monitoring dashboard | React dashboard with live feeds, alerts, and analytics |

---

## 3. System Goals

### Primary Goals (MUST-HAVE)

1. **Real-time person detection** — Detect all persons in camera feeds at ≥15 FPS
2. **Multi-object tracking** — Assign persistent IDs to tracked persons across frames
3. **Face recognition** — Classify persons as known (enrolled) or unknown (stranger)
4. **Stranger alerts** — Generate real-time alerts when unknown persons are detected
5. **Action recognition** — Classify human actions (fight, fall, running, walking)
6. **Anomaly detection** — Score and classify anomalous behavior
7. **Real-time dashboard** — Live camera feeds with overlays, alert panel, statistics
8. **WebSocket alerts** — Push alerts to dashboard instantly
9. **Evidence replay** — Auto-capture and store video clips around anomaly events
10. **REST API** — Full CRUD for cameras, events, alerts, persons

### Secondary Goals (IMPORTANT)

11. **Multi-camera support** — Process 2-4 cameras concurrently
12. **Heatmap analytics** — Visualize person density over time
13. **Incident reports** — Generate summaries of detected anomalies

### Stretch Goals (WOW / OPTIONAL)

14. **AI explanation system** — Natural language descriptions of why alerts triggered
15. **Cross-camera tracking** — Re-identify persons across different cameras
16. **AI security assistant** — LLM-powered natural language queries over event history

---

## 4. System Capabilities

### 4.1 AI Capabilities

| Capability | Model/Algorithm | Output |
|---|---|---|
| Person Detection | YOLOv11 | Bounding boxes + confidence scores |
| Multi-Object Tracking | ByteTrack | Persistent track IDs per person |
| Face Detection | InsightFace (RetinaFace) | Face bounding boxes |
| Face Recognition | InsightFace (ArcFace) | 512-d embeddings, identity match |
| Pose Estimation | MediaPipe Pose | 33 body keypoints per person |
| Action Recognition | CNN + LSTM (custom) | Action class + confidence |
| Anomaly Detection | Rule engine + scoring | Anomaly score 0-100, severity level |

### 4.2 System Capabilities

| Capability | Description |
|---|---|
| Real-time streaming | WebSocket-based frame streaming to dashboard |
| Event persistence | All events stored in PostgreSQL with timestamps |
| Evidence capture | Circular buffer captures ±30s around events |
| Alert management | Create, acknowledge, resolve alert lifecycle |
| Camera management | Add/remove/configure cameras via API |
| Person enrollment | Upload face images to register known persons |

---

## 5. Non-Functional Requirements

### 5.1 Performance

| Metric | Target | Rationale |
|---|---|---|
| Detection FPS | ≥15 FPS per camera | Minimum for smooth real-time perception |
| Alert latency | <2 seconds end-to-end | From detection to dashboard notification |
| API response time | <200ms (p95) | Standard web API performance |
| Dashboard load time | <3 seconds | First meaningful paint |
| Concurrent cameras | 2-4 cameras | Thesis scope, single-GPU constraint |

### 5.2 Reliability

- Camera auto-reconnect on connection loss (retry with exponential backoff)
- Graceful degradation: if face recognition is slow, detection + tracking continue
- Event deduplication: same anomaly within 30s window → single alert

### 5.3 Maintainability

- Clean architecture with separation of concerns
- Type-annotated Python (mypy compatible)
- TypeScript for frontend
- Modular AI pipeline (each stage independently replaceable)
- Comprehensive logging with structured output

### 5.4 Security

- API authentication via JWT tokens (OPTIONAL for thesis, but architecture supports it)
- WebSocket connections validated
- Face embedding data treated as PII — not exposed in API responses
- Environment-based configuration (no secrets in code)

### 5.5 Deployability

- Single `docker-compose up` to start entire system
- Environment-specific configs via `.env` files
- Nginx reverse proxy for production routing
- Health check endpoints for all services

---

## 6. Scope Boundaries

### In Scope

- Single-server deployment (thesis demo environment)
- Webcam + RTSP camera sources
- Person-focused detection (not vehicles, animals, etc.)
- Pre-trained YOLO + InsightFace models (no custom training for detection/face)
- Custom-trained action recognition model (CNN+LSTM on public datasets)

### Out of Scope

- Cloud deployment (AWS/GCP)
- Mobile application
- Audio analysis
- License plate recognition
- Distributed multi-server architecture
- End-user authentication/authorization system (admin-only for thesis)

---

## 7. Success Criteria

| Criteria | Measurement |
|---|---|
| Person detection accuracy | mAP ≥ 0.7 on test footage |
| Face recognition accuracy | ≥90% on enrolled persons |
| Action recognition accuracy | ≥80% on 4-class classification |
| Real-time performance | ≥15 FPS sustained on single GPU |
| System stability | 1-hour continuous run without crash |
| Thesis demo | Live demo with all core features working |
