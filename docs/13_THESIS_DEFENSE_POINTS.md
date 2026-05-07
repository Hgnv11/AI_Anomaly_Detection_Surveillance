# THESIS DEFENSE POINTS

## 1. Engineering Decisions

### 1.1 Why Modular Monolith Instead of Microservices?

**Decision:** Single codebase with separated processes (backend + AI worker), not microservices.

**Defense Points:**
- Microservices solve organizational scaling (many teams), not technical scaling. This is a single-developer thesis.
- Network overhead between microservices would actually *reduce* performance for our real-time pipeline.
- Debugging is dramatically simpler with shared codebase.
- Docker Compose gives us process isolation without microservice complexity.
- The architecture *supports* future decomposition: clear module boundaries, Redis pub/sub communication, independent deployability.

**Counter-argument preparation:**
> "Why not use a message queue like RabbitMQ?"  
> Redis pub/sub provides sufficient messaging semantics for our use case. We don't need message persistence or complex routing — events are consumed immediately by the backend. Redis also serves double duty as our frame cache, reducing infrastructure components.

### 1.2 Why FastAPI Over Django/Flask?

**Decision:** FastAPI for backend.

**Defense Points:**
- Native async/await — critical for WebSocket handling and non-blocking I/O
- Built-in Pydantic validation — automatic request/response schema validation
- OpenAPI documentation generated automatically
- Modern Python type hints throughout
- WebSocket support is first-class, not a third-party extension
- Performance: FastAPI is one of the fastest Python web frameworks (on par with Node.js Express)

### 1.3 Why PostgreSQL Over MongoDB?

**Decision:** PostgreSQL relational database.

**Defense Points:**
- Our data is inherently relational: cameras → events → alerts → persons
- Strong consistency guarantees (ACID) — important for alert state management
- JSONB columns give us document-like flexibility where needed (event `data` field)
- Mature tooling: Alembic migrations, SQLAlchemy ORM
- Better for complex queries (join events with persons, filter by time ranges)

**When would MongoDB be better?**
- If we stored raw AI model outputs (embeddings, keypoint sequences) as primary data
- If schema changed frequently during development
- For our case: the schema is well-defined, so relational is the right choice

### 1.4 Why Zustand Over Redux?

**Decision:** Zustand for frontend state management.

**Defense Points:**
- Redux requires 3x more boilerplate: actions, action creators, reducers, selectors
- Zustand stores are plain JavaScript — no learning curve for team members
- Built-in subscription support (ideal for WebSocket updates)
- No Provider wrapper needed — reduces component tree depth
- For thesis-scale app (6 pages, ~10 stores), Redux is overengineering

---

## 2. AI Architecture Decisions

### 2.1 Why YOLOv11 Over Faster R-CNN or SSD?

**Decision:** YOLOv11 for person detection.

**Defense Points:**
- **Speed:** YOLOv11n achieves ~25 FPS on consumer GPU — essential for real-time
- **Accuracy:** mAP comparable to two-stage detectors on person class
- **Simplicity:** Single-shot detection, no region proposal network
- **Community:** Ultralytics library provides pre-trained weights, easy API, export to TensorRT

**Comparison table for defense:**

| Detector | FPS (GPU) | mAP (person) | Complexity |
|---|---|---|---|
| YOLOv11n | ~25 | 0.71 | Low |
| YOLOv11s | ~18 | 0.75 | Low |
| Faster R-CNN | ~5 | 0.78 | High |
| SSD MobileNet | ~30 | 0.65 | Low |

**Trade-off:** We sacrifice ~3% mAP for 5x speed improvement. For surveillance, speed is more critical than marginal accuracy.

### 2.2 Why ByteTrack Over DeepSORT?

**Decision:** ByteTrack for multi-object tracking.

**Defense Points:**
- DeepSORT requires a separate appearance feature extractor (additional model, additional latency)
- ByteTrack uses only detection confidence for association — no feature extraction needed
- ByteTrack recovers "lost" detections using low-confidence boxes that DeepSORT discards
- Published results show ByteTrack outperforms DeepSORT on MOT benchmarks
- Simpler to implement and maintain

**Key insight for defense:**
> "ByteTrack's key innovation is associating *all* detection boxes, including low-confidence ones, with existing tracks. This reduces ID switches in crowded scenes because occluded persons often have low-confidence detections that ByteTrack can still match."

### 2.3 Why InsightFace Over FaceNet/dlib?

**Decision:** InsightFace (RetinaFace + ArcFace) for face detection and recognition.

**Defense Points:**
- RetinaFace provides face detection + 5-point landmarks in one pass
- ArcFace embedding is state-of-the-art for face verification (LFW: 99.83%)
- InsightFace library provides pre-trained models, no custom training needed
- 512-d embeddings are compact enough for real-time cosine similarity matching
- Handles various poses and lighting better than dlib's HOG-based detector

### 2.4 Why CNN+LSTM Over Transformer?

**Decision:** CNN feature extraction + LSTM temporal modeling for action recognition.

**Defense Points:**
- LSTM is natural for temporal sequences (pose keypoints over time)
- Transformer models (TimeSformer, ViViT) are more accurate but significantly slower
- For 4 action classes, LSTM provides sufficient accuracy
- Easier to train with limited dataset (transformer models need more data)
- CNN extracts spatial features from keypoints, LSTM learns temporal patterns

**Architecture justification:**
```
Input: 30 frames × 33 keypoints × 3 coords = 30 × 99 features
CNN: 99 → 256 → 128 (per-frame spatial features)
LSTM: 128 hidden × 2 layers (temporal modeling)
Output: 4 classes (walk, run, fight, fall)
```

### 2.5 Why Rule-Based Anomaly Detection Over Learned Models?

**Decision:** Rule-based anomaly scoring instead of autoencoder/GAN.

**Defense Points:**
- **Interpretability:** Rules produce human-readable explanations ("Unknown person detected at night")
- **Tunability:** Thresholds can be adjusted without retraining
- **No training data needed:** Anomaly detection datasets for surveillance are limited
- **Transparency:** For security systems, operators need to understand *why* alerts fire
- **Sufficient accuracy:** For defined anomaly types (unknown person, fighting), rules capture the patterns well

**When would learned models be better?**
- Detecting novel/unknown anomaly types not predefined in rules
- When anomaly patterns are too complex for hand-crafted rules
- For our case: we have well-defined anomaly types, making rules the pragmatic choice

---

## 3. Real-time Challenges

### 3.1 Challenge: Frame Processing Latency

**Problem:** AI inference takes 30-60ms per frame. At 30 FPS, frames arrive every 33ms. We can't process every frame.

**Solution:**
- Process at 15 FPS (every 2nd frame) — sufficient for human perception
- Use frame skipping when pipeline falls behind
- Separate camera capture thread from processing thread
- Display latest processed frame, not every captured frame

### 3.2 Challenge: WebSocket Bandwidth

**Problem:** Streaming JPEG frames at 15 FPS × 4 cameras = significant bandwidth.

**Solution:**
- Compress frames to JPEG quality 70 (reduces size ~60% vs quality 95)
- Only stream cameras that the user is actively viewing
- Reduce resolution for grid view (4 cameras), full resolution for single view
- Backend throttles frame rate based on client capabilities

### 3.3 Challenge: AI Worker ↔ Backend Communication

**Problem:** AI worker produces events at high rate. Backend must persist and broadcast without becoming a bottleneck.

**Solution:**
- Redis pub/sub for decoupled communication (AI worker doesn't wait for backend)
- Backend batches database inserts (every 1 second, not every event)
- Detection events are throttled (1 per second per camera for DB)
- Alerts are processed immediately (low volume, high importance)

### 3.4 Challenge: Memory Management

**Problem:** Storing frame buffers, pose histories, and track states for multiple cameras consumes significant memory.

**Solution:**
- Replay buffer uses JPEG-compressed frames (5x memory reduction)
- Pose history limited to 30 frames per track (deque with maxlen)
- Deleted tracks have all associated state cleaned up
- Maximum 450 frames (30 seconds) in replay buffer per camera

---

## 4. Scalability Decisions

### 4.1 How Does the System Scale?

**Current design supports:**

| Scaling Dimension | Strategy | Limit |
|---|---|---|
| More cameras | One AI worker process per camera | Limited by GPU memory/cores |
| More users (dashboard) | Backend is stateless, add instances | Nginx load balancing |
| More events | PostgreSQL handles millions of rows with proper indexes | Partition by time if needed |
| Faster inference | TensorRT model export, FP16 precision | 2-3x improvement |

### 4.2 What Would Change at Enterprise Scale?

| Component | Thesis | Enterprise |
|---|---|---|
| AI Workers | 1-4 processes on single server | Kubernetes pods with GPU nodes |
| Database | Single PostgreSQL | PostgreSQL with read replicas + TimescaleDB |
| Message Broker | Redis pub/sub | Apache Kafka for durable event streaming |
| Storage | Local filesystem | S3-compatible object storage |
| Monitoring | Log files | Prometheus + Grafana |

**Defense point:** "Our architecture makes the transition path clear. The Redis pub/sub interface is the same whether the AI worker runs locally or on a remote server. The REST API is stateless and horizontally scalable."

---

## 5. Optimization Decisions

### 5.1 Why FP16 Over FP32?

- FP16 inference uses half the memory and is ~2x faster on modern GPUs
- Accuracy loss is negligible for detection tasks (<0.5% mAP difference)
- NVIDIA GPUs have dedicated Tensor Cores for FP16

### 5.2 Why Conditional Face Recognition?

- Face recognition is the most expensive pipeline stage (~20ms per face)
- Running on every frame wastes compute — a person's face doesn't change in 1 second
- Our strategy: run on new tracks, re-verify every 30 frames, run more frequently if confidence is low
- Amortized cost: ~0.7ms per frame instead of ~20ms

### 5.3 Why JPEG Over H.264 for WebSocket Frames?

- JPEG: Simple encoding, universal browser support, no codec negotiation
- H.264: Better compression, but requires WebRTC or MSE for browser playback
- For thesis (LAN deployment), JPEG bandwidth is acceptable
- H.264 would be the choice for internet-facing deployment

---

## 6. Defense Talking Points

### 6.1 Opening Statement

> "This project demonstrates a production-grade AI surveillance system that fuses multiple deep learning models — object detection, multi-object tracking, face recognition, and action recognition — into a unified real-time anomaly detection pipeline. The system autonomously understands who is in the camera, what they are doing, and whether it is anomalous, then alerts operators with evidence."

### 6.2 Technical Depth Questions

**Q: How do you handle occlusion in tracking?**
> "ByteTrack's key advantage is handling occlusion. When a person is partially occluded, YOLO produces a low-confidence detection. DeepSORT would discard this. ByteTrack performs a second round of association using these low-confidence detections, matching them to existing tracks based on IoU. This significantly reduces ID switches during occlusion."

**Q: What is your face recognition accuracy?**
> "Using InsightFace's ArcFace model with cosine similarity matching, we achieve >90% accuracy on enrolled persons with 3+ enrollment images per person. We set the match threshold at 0.5 cosine similarity — this balances precision (avoiding false matches) with recall (not missing known persons). The threshold is configurable per deployment."

**Q: How do you prevent false alarms?**
> "We use three strategies: (1) Temporal smoothing — anomaly state decays gradually, so momentary misclassifications don't trigger alerts. (2) Minimum confirmation — an anomaly must persist for 5+ consecutive frames. (3) Cooldown — the same anomaly type for the same track is suppressed for 30 seconds after the first alert."

**Q: What is your FPS and what limits it?**
> "We achieve 15-25 FPS on an NVIDIA GPU. The bottleneck is pose estimation (MediaPipe) when multiple persons are detected — we process up to 5 persons per frame. We optimize with FP16 inference, conditional face recognition (every 30th frame), and frame skipping when the pipeline falls behind."

**Q: How is this different from existing surveillance products?**
> "Commercial systems like Hikvision or Dahua provide basic motion detection and some face recognition. Our system adds: (1) Multi-model fusion — combining detection, tracking, face recognition, and action recognition in one pipeline. (2) Contextual anomaly detection — understanding that 'unknown person at 3AM' is different from 'unknown person at 3PM'. (3) Evidence replay — automatic clip capture around anomaly events. (4) Fully open-source stack — no vendor lock-in."

### 6.3 Architecture Questions

**Q: Why not use a cloud-based AI service?**
> "Latency. Cloud APIs add 100-500ms round-trip per frame. For real-time surveillance at 15 FPS, we need <66ms per frame. On-premises inference is the only option for real-time processing. Additionally, surveillance data is sensitive — sending camera feeds to cloud services raises privacy concerns."

**Q: How would you deploy this for a real building?**
> "The Docker Compose stack can deploy on a single workstation with a GPU. For a larger deployment: (1) Run AI workers on GPU servers, one per 4 cameras. (2) Backend and database on a separate server. (3) RTSP cameras connected via building network. (4) Dashboard accessible via corporate intranet. The architecture requires no changes — only scaling the number of AI worker instances."

### 6.4 Closing Statement

> "This project demonstrates that a small team can build a sophisticated AI surveillance system using open-source tools and production engineering practices. The modular architecture, comprehensive documentation, and real-time pipeline design make this system maintainable, extensible, and ready for real-world deployment."
