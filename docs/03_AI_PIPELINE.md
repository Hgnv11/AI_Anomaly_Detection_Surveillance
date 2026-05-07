# AI PIPELINE

## 1. Pipeline Overview

The AI pipeline is the core intelligence layer. It processes raw camera frames through a sequence of AI models and rule engines to produce structured detection events and anomaly alerts.

### Design Philosophy

- **Modular stages**: Each AI stage is an independent module with a defined interface. You can swap YOLOv11 for YOLOv12 without touching the tracker.
- **Conditional execution**: Not every stage runs on every frame. Face recognition only runs when a new track appears or at intervals.
- **Fail-safe**: If one stage fails (e.g., face recognition timeout), downstream stages receive partial data and degrade gracefully.
- **Shared state**: Pipeline state (tracks, identities, pose history) is maintained in-memory per camera worker.

```mermaid
graph LR
    A[Raw Frame] --> B[YOLO Detection]
    B --> C[ByteTrack]
    C --> D[Face Recognition]
    C --> E[Pose Estimation]
    E --> F[Action Recognition]
    D --> G[Anomaly Engine]
    F --> G
    G --> H[Event/Alert Output]
```

---

## 2. Stage 1 — Person Detection (YOLOv11)

### Purpose
Detect all persons in the camera frame with bounding boxes and confidence scores.

### Model
- **YOLOv11n** (nano) for speed, or **YOLOv11s** (small) for accuracy
- Pre-trained on COCO dataset (class 0 = person)
- Filter to class `person` only — we ignore other COCO classes

### Input
```python
frame: np.ndarray  # BGR image, shape (H, W, 3)
```

### Output
```python
@dataclass
class Detection:
    bbox: tuple[float, float, float, float]  # (x1, y1, x2, y2) pixel coords
    confidence: float                          # 0.0 - 1.0
    class_id: int                              # 0 = person
```

### Configuration

| Parameter | Default | Description |
|---|---|---|
| `model_size` | `yolov11n` | Model variant (n/s/m) |
| `confidence_threshold` | `0.5` | Minimum detection confidence |
| `iou_threshold` | `0.45` | NMS IoU threshold |
| `input_size` | `640` | Model input resolution |
| `device` | `cuda:0` | Inference device |
| `half_precision` | `True` | FP16 inference for speed |

### Implementation Notes

```python
class YOLODetector:
    def __init__(self, model_path: str, conf_thresh: float = 0.5, device: str = "cuda:0"):
        self.model = YOLO(model_path)
        self.model.to(device)
        self.conf_thresh = conf_thresh
    
    def detect(self, frame: np.ndarray) -> list[Detection]:
        results = self.model(frame, conf=self.conf_thresh, classes=[0], verbose=False)
        # Parse results into Detection objects
        ...
```

### Performance Target
- ≥25 FPS on NVIDIA GPU with FP16
- ≥10 FPS on CPU (fallback)

### Dangerous Object Detection (OPTIONAL)

In addition to persons, YOLO can detect dangerous objects from COCO:
- knife (class 43)
- baseball bat (class 34)
- scissors (class 76)

Filter these classes alongside persons for weapon detection.

---

## 3. Stage 2 — Multi-Object Tracking (ByteTrack)

### Purpose
Assign persistent track IDs to detected persons across frames. Without tracking, each frame's detections are independent — we cannot know if "person in frame 1" is "person in frame 2".

### Algorithm: ByteTrack

**Why ByteTrack over DeepSORT?**
- ByteTrack uses detection confidence for association, no appearance features needed
- Faster (no per-detection feature extraction)
- Better performance on crowded scenes
- Simpler to implement and maintain

### Input
```python
detections: list[Detection]  # From YOLO
```

### Output
```python
@dataclass
class Track:
    track_id: int                              # Persistent ID across frames
    bbox: tuple[float, float, float, float]    # Updated bounding box
    confidence: float
    age: int                                    # Frames since track started
    hits: int                                   # Consecutive detection count
    time_since_update: int                      # Frames since last detection
    is_confirmed: bool                          # Track confirmed (hits > threshold)
    velocity: tuple[float, float]              # Estimated pixel velocity (vx, vy)
    trajectory: list[tuple[float, float]]      # Center point history (last N frames)
```

### Configuration

| Parameter | Default | Description |
|---|---|---|
| `track_thresh` | `0.5` | Threshold for first association |
| `track_buffer` | `30` | Frames to keep lost tracks |
| `match_thresh` | `0.8` | IoU threshold for matching |
| `max_trajectory_len` | `50` | Max trajectory history points |

### Track Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Tentative : New detection
    Tentative --> Confirmed : hits >= 3
    Tentative --> Deleted : time_since_update > buffer
    Confirmed --> Confirmed : Matched in frame
    Confirmed --> Lost : Not matched in frame
    Lost --> Confirmed : Re-matched
    Lost --> Deleted : time_since_update > buffer
    Deleted --> [*]
```

### Speed Calculation

```python
# Pixel velocity per frame
velocity = (current_center - previous_center) / dt

# Approximate real-world speed requires camera calibration
# For thesis: use pixel velocity as relative speed indicator
```

---

## 4. Stage 3 — Face Recognition (InsightFace)

### Purpose
For each tracked person, detect their face and determine if they are a known (enrolled) or unknown person.

### Sub-stages

#### 4.1 Face Detection (RetinaFace)
- Crop person bounding box from frame
- Run RetinaFace on cropped region
- Extract face bounding box + 5 landmark points

#### 4.2 Face Quality Filter
Before running recognition, filter out low-quality faces:
- **Size**: Face bbox must be ≥ 40x40 pixels
- **Blur**: Laplacian variance < threshold → skip
- **Angle**: Face landmarks indicate excessive yaw/pitch → skip

#### 4.3 Face Embedding (ArcFace)
- Align face using 5 landmarks
- Generate 512-dimensional embedding vector
- Normalize to unit vector

#### 4.4 Identity Matching
- Compare embedding against enrolled person database
- Use cosine similarity
- Threshold: similarity ≥ 0.5 → match, else unknown

### Input
```python
frame: np.ndarray           # Full frame
tracks: list[Track]         # Tracked persons with bboxes
```

### Output
```python
@dataclass
class FaceResult:
    track_id: int
    face_bbox: tuple[float, float, float, float] | None
    embedding: np.ndarray | None    # 512-d vector
    person_id: int | None           # Matched person ID or None
    person_name: str | None         # Matched person name or "Unknown"
    similarity: float               # Cosine similarity score
    is_known: bool                  # True if matched to enrolled person
```

### Execution Strategy

Face recognition is expensive. It should NOT run on every frame for every track.

| Trigger | Action |
|---|---|
| New track appears | Run face recognition immediately |
| Track already identified | Skip for 30 frames, then re-verify |
| Track lost and re-confirmed | Run recognition again |
| Identity confidence < 0.6 | Re-run more frequently (every 10 frames) |

### Face Enrollment Flow

```mermaid
sequenceDiagram
    participant User
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Face as InsightFace

    User->>API: POST /api/persons (name + images)
    API->>Face: Generate embeddings for each image
    Face-->>API: 512-d embedding vectors
    API->>DB: Store person + embeddings
    API-->>User: 201 Created
```

### Enrolled Person Database Schema

Each person can have multiple face embeddings (different angles, lighting):
```
person_id: 1
person_name: "Nguyen Van A"
embeddings: [emb1, emb2, emb3]  # Average or store all
role: "employee"
```

### Matching Algorithm

```python
def match_face(embedding: np.ndarray, enrolled: list[PersonEmbedding]) -> FaceResult:
    best_match = None
    best_similarity = 0.0
    
    for person in enrolled:
        similarity = cosine_similarity(embedding, person.embedding)
        if similarity > best_similarity:
            best_similarity = similarity
            best_match = person
    
    if best_similarity >= MATCH_THRESHOLD:
        return FaceResult(person_id=best_match.id, is_known=True, ...)
    else:
        return FaceResult(person_id=None, is_known=False, ...)
```

---

## 5. Stage 4 — Pose Estimation (MediaPipe)

### Purpose
Extract body skeleton keypoints for each tracked person. These keypoints feed into the action recognition model.

### Model
- **MediaPipe Pose** (BlazePose)
- 33 keypoints per person
- Includes visibility confidence per keypoint

### Input
```python
frame: np.ndarray       # Full frame
tracks: list[Track]     # Person bounding boxes
```

### Output
```python
@dataclass
class PoseResult:
    track_id: int
    keypoints: np.ndarray           # Shape (33, 3) — x, y, visibility
    normalized_keypoints: np.ndarray # Shape (33, 3) — normalized to [0,1]
```

### Key Keypoints for Action Recognition

| Index | Keypoint | Use |
|---|---|---|
| 0 | Nose | Head position |
| 11-12 | Shoulders | Upper body orientation |
| 13-14 | Elbows | Arm movement |
| 15-16 | Wrists | Punch/strike detection |
| 23-24 | Hips | Fall detection |
| 25-26 | Knees | Running/walking gait |
| 27-28 | Ankles | Movement speed |

### Performance Note
MediaPipe is designed for single-person pose estimation. For multi-person:
- Crop each tracked person and run MediaPipe per-crop
- Limit to top 4-5 tracked persons per frame to maintain FPS

---

## 6. Stage 5 — Action Recognition (CNN + LSTM)

### Purpose
Classify what action each tracked person is performing based on temporal pose sequences.

### Architecture

```mermaid
graph LR
    A[Pose Sequence 30 frames] --> B[Feature Extraction CNN]
    B --> C[LSTM Temporal Model]
    C --> D[Softmax Classifier]
    D --> E[Action Class + Confidence]
```

### Action Classes

| Class | Label | Description |
|---|---|---|
| 0 | `walking` | Normal walking |
| 1 | `running` | Fast movement |
| 2 | `fighting` | Aggressive physical contact |
| 3 | `falling` | Person falling to ground |

### Input
```python
pose_sequence: np.ndarray  # Shape (T, 33, 3) — T frames of keypoints
# T = 30 frames (1 second at 30 FPS)
```

### Output
```python
@dataclass
class ActionResult:
    track_id: int
    action: str              # "walking", "running", "fighting", "falling"
    confidence: float        # 0.0 - 1.0
    pose_sequence_length: int
```

### Model Architecture

```python
class ActionRecognitionModel(nn.Module):
    def __init__(self, input_size=99, hidden_size=128, num_classes=4):
        super().__init__()
        # Feature extraction
        self.features = nn.Sequential(
            nn.Linear(input_size, 256),
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(256, 128),
            nn.ReLU(),
        )
        # Temporal modeling
        self.lstm = nn.LSTM(128, hidden_size, num_layers=2, batch_first=True, dropout=0.3)
        # Classifier
        self.classifier = nn.Linear(hidden_size, num_classes)
    
    def forward(self, x):
        # x: (batch, seq_len, 99)  — 33 keypoints × 3 coords
        batch, seq_len, features = x.shape
        x = x.view(batch * seq_len, features)
        x = self.features(x)
        x = x.view(batch, seq_len, -1)
        _, (hn, _) = self.lstm(x)
        out = self.classifier(hn[-1])
        return out
```

### Training Data

| Dataset | Classes | Use |
|---|---|---|
| NTU RGB+D | fight, fall | Primary action dataset |
| UCF Crime | fight | Supplementary |
| Custom webcam recordings | walking, running | Capture in thesis environment |

### Sliding Window Inference

```python
class ActionClassifier:
    def __init__(self, model, window_size=30, stride=10):
        self.window_size = window_size
        self.stride = stride
        self.buffers: dict[int, deque] = {}  # track_id → pose buffer
    
    def update(self, track_id: int, pose: np.ndarray) -> ActionResult | None:
        if track_id not in self.buffers:
            self.buffers[track_id] = deque(maxlen=self.window_size)
        
        self.buffers[track_id].append(pose.flatten())
        
        if len(self.buffers[track_id]) >= self.window_size:
            sequence = np.array(self.buffers[track_id])
            prediction = self.model(torch.tensor(sequence).unsqueeze(0))
            action_id = prediction.argmax().item()
            confidence = prediction.softmax(-1).max().item()
            return ActionResult(track_id=track_id, action=LABELS[action_id], confidence=confidence)
        
        return None  # Not enough frames yet
```

---

## 7. Stage 6 — Anomaly Scoring Engine

### Purpose
Combine outputs from all AI stages into a unified anomaly score that determines if an alert should be triggered.

### Design: Rule-Based + Score Fusion

We use a rule-based approach rather than a learned anomaly detector because:
1. Interpretable — can explain *why* an alert triggered
2. Tunable — thresholds can be adjusted without retraining
3. Sufficient for thesis scope

### Anomaly Rules

| Rule ID | Condition | Base Score | Severity |
|---|---|---|---|
| `R001` | Unknown person detected | 40 | `medium` |
| `R002` | Fighting action, confidence > 0.7 | 80 | `critical` |
| `R003` | Person falling, confidence > 0.7 | 70 | `high` |
| `R004` | Running in restricted zone | 50 | `medium` |
| `R005` | Unknown person + night time (22:00-06:00) | 60 | `high` |
| `R006` | Multiple unknown persons (≥3) | 70 | `high` |
| `R007` | Loitering (same area > 5 min) | 30 | `low` |
| `R008` | Dangerous object detected | 90 | `critical` |

### Score Calculation

```python
class AnomalyEngine:
    def evaluate(self, context: PipelineContext) -> AnomalyResult:
        scores = []
        triggered_rules = []
        
        for rule in self.rules:
            if rule.matches(context):
                scores.append(rule.base_score * rule.confidence_weight)
                triggered_rules.append(rule.id)
        
        if not scores:
            return AnomalyResult(score=0, severity="none", triggered_rules=[])
        
        # Final score: max of triggered rule scores (not sum, to avoid inflation)
        final_score = max(scores)
        severity = self.score_to_severity(final_score)
        
        return AnomalyResult(
            score=final_score,
            severity=severity,
            triggered_rules=triggered_rules,
            description=self.generate_description(triggered_rules, context)
        )
    
    def score_to_severity(self, score: float) -> str:
        if score >= 70: return "critical"
        if score >= 50: return "high"
        if score >= 30: return "medium"
        if score >= 10: return "low"
        return "none"
```

### Temporal Smoothing

To avoid alert flicker (alert → no alert → alert within seconds):

```python
class TemporalSmoother:
    """Maintain anomaly state for each track across frames."""
    
    def __init__(self, sustain_frames=30, decay_rate=0.95):
        self.states: dict[int, float] = {}
    
    def update(self, track_id: int, raw_score: float) -> float:
        prev = self.states.get(track_id, 0.0)
        
        if raw_score > prev:
            # Immediate escalation
            smoothed = raw_score
        else:
            # Gradual decay
            smoothed = max(raw_score, prev * self.decay_rate)
        
        self.states[track_id] = smoothed
        return smoothed
```

### False Positive Reduction

| Strategy | Description |
|---|---|
| Minimum confirmation frames | Anomaly must persist for ≥5 consecutive frames |
| Cooldown period | Same anomaly type + track → suppress for 30 seconds |
| Confidence weighting | Low-confidence detections reduce final score |
| Zone awareness | Some rules only apply in specific camera zones |

---

## 8. Replay Buffering

### Purpose
When an anomaly is detected, save a video clip containing the event context (before + during + after).

### Design: Circular Frame Buffer

```python
class ReplayBuffer:
    def __init__(self, buffer_seconds=30, fps=15):
        self.buffer_size = buffer_seconds * fps  # 450 frames
        self.buffer: deque[tuple[float, np.ndarray]] = deque(maxlen=self.buffer_size)
    
    def add_frame(self, timestamp: float, frame: np.ndarray):
        self.buffer.append((timestamp, frame))
    
    def save_clip(self, event_id: str, pre_seconds=10, post_seconds=5) -> str:
        """Save clip from buffer. Call this when anomaly detected."""
        # Collect frames from -10s to +5s around trigger
        # Write to MP4 using cv2.VideoWriter
        output_path = f"storage/clips/{event_id}.mp4"
        ...
        return output_path
```

### Clip Metadata

```python
@dataclass
class ReplayClip:
    clip_id: str
    event_id: str
    camera_id: int
    start_time: datetime
    end_time: datetime
    duration_seconds: float
    file_path: str
    file_size_bytes: int
    thumbnail_path: str
```

### Storage Strategy

| Setting | Value | Rationale |
|---|---|---|
| Buffer size | 30 seconds | Captures context before event |
| Pre-event clip | 10 seconds | Shows what happened before |
| Post-event clip | 5 seconds | Shows aftermath |
| Clip format | MP4 (H.264) | Universal playback |
| Clip resolution | Same as detection input | No additional scaling |
| Retention | 7 days | Auto-delete old clips via cron |
| Max storage | 10 GB | Configurable limit |

---

## 9. Pipeline Orchestrator

### Purpose
Coordinate all pipeline stages for each camera, managing frame flow, conditional execution, and result aggregation.

```python
class PipelineOrchestrator:
    def __init__(self, camera_id: int):
        self.camera_id = camera_id
        self.detector = YOLODetector(...)
        self.tracker = ByteTracker(...)
        self.face_recognizer = FaceRecognizer(...)
        self.pose_estimator = PoseEstimator(...)
        self.action_classifier = ActionClassifier(...)
        self.anomaly_engine = AnomalyEngine(...)
        self.replay_buffer = ReplayBuffer(...)
        self.publisher = RedisPublisher(...)
        
        self.frame_count = 0
        self.face_schedule: dict[int, int] = {}  # track_id → next face frame
    
    def process_frame(self, frame: np.ndarray, timestamp: float) -> PipelineResult:
        self.frame_count += 1
        self.replay_buffer.add_frame(timestamp, frame)
        
        # Stage 1: Detection (every frame)
        detections = self.detector.detect(frame)
        
        if not detections:
            return PipelineResult.empty()
        
        # Stage 2: Tracking (every frame)
        tracks = self.tracker.update(detections)
        
        # Stage 3: Face Recognition (conditional)
        face_results = {}
        for track in tracks:
            if self._should_run_face(track):
                face_results[track.track_id] = self.face_recognizer.recognize(frame, track)
        
        # Stage 4: Pose Estimation (every frame, limited persons)
        pose_results = {}
        for track in tracks[:5]:  # Limit to top 5 tracks
            pose_results[track.track_id] = self.pose_estimator.estimate(frame, track)
        
        # Stage 5: Action Recognition (when pose buffer ready)
        action_results = {}
        for track_id, pose in pose_results.items():
            action = self.action_classifier.update(track_id, pose.keypoints)
            if action:
                action_results[track_id] = action
        
        # Stage 6: Anomaly Scoring
        context = PipelineContext(
            tracks=tracks,
            faces=face_results,
            actions=action_results,
            timestamp=timestamp,
            camera_id=self.camera_id
        )
        anomaly = self.anomaly_engine.evaluate(context)
        
        # Publish results
        if anomaly.score > 0:
            self.publisher.publish_event(context, anomaly)
        
        if anomaly.severity in ("high", "critical"):
            clip_path = self.replay_buffer.save_clip(event_id=anomaly.event_id)
            self.publisher.publish_alert(anomaly, clip_path)
        
        # Publish annotated frame for dashboard
        annotated = self._draw_annotations(frame, tracks, face_results, action_results, anomaly)
        self.publisher.publish_frame(self.camera_id, annotated)
        
        return PipelineResult(tracks, face_results, action_results, anomaly)
```

---

## 10. Optimization Strategies

### 10.1 GPU Optimization

| Strategy | Impact | Implementation |
|---|---|---|
| FP16 inference | ~2x speed for YOLO | `model.half()` |
| Batch inference | Better GPU utilization | Batch multiple crops for face/pose |
| CUDA streams | Overlap compute and data transfer | PyTorch CUDA streams |
| TensorRT export | 3-5x speed for YOLO | `model.export(format='engine')` (OPTIONAL) |

### 10.2 CPU Optimization

| Strategy | Impact | Implementation |
|---|---|---|
| Frame skipping | Proportional FPS gain | Process every Nth frame |
| Resolution scaling | Quadratic speed gain | Resize to 640px before detection |
| ROI processing | Skip empty regions | Only run face/pose on person crops |

### 10.3 Memory Optimization

| Strategy | Impact | Implementation |
|---|---|---|
| Frame buffer compression | ~5x memory reduction | Store JPEG-compressed frames in replay buffer |
| Tracking cleanup | Prevent memory leak | Delete state for deleted tracks |
| Pose buffer limit | Bounded memory | `deque(maxlen=30)` per track |
| Periodic GC | Prevent fragmentation | `gc.collect()` every 1000 frames |

### 10.4 Pipeline Optimization Summary

```
Target: ≥15 FPS per camera on NVIDIA GPU

Budget per frame at 15 FPS = 66ms

YOLO detection:    ~15ms (FP16, 640px input)
ByteTrack:         ~2ms  (CPU, lightweight)
Face recognition:  ~20ms (but only every 30th frame → amortized ~0.7ms)
Pose estimation:   ~10ms per person × 3 persons = ~30ms
Action classifier: ~2ms  (LSTM forward pass)
Anomaly engine:    ~1ms  (rule evaluation)
Drawing + publish: ~5ms
─────────────────────────────────
Total:             ~56ms → ~18 FPS ✓
```
