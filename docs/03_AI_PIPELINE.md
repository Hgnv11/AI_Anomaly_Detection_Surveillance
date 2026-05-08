# AI PIPELINE

## 1. Tổng quan về Pipeline

AI pipeline là lớp thông minh cốt lõi. Nó xử lý các camera frame thô thông qua một chuỗi các mô hình AI và công cụ quy tắc để tạo ra các sự kiện phát hiện có cấu trúc và cảnh báo bất thường.

### Triết lý thiết kế

- **Các giai đoạn mô-đun**: Mỗi giai đoạn AI là một mô-đun độc lập với giao diện xác định. Bạn có thể trao đổi YOLOv11 lấy YOLOv12 mà không cần chạm vào tracker.
- **Conditional execution**: Không phải mọi giai đoạn đều chạy trên mọi frame. Face recognition chỉ chạy khi track mới xuất hiện hoặc theo từng khoảng thời gian.
- **Fail-safe**: Nếu một giai đoạn bị lỗi (ví dụ: hết thời gian chờ face recognition), các giai đoạn xuôi dòng sẽ nhận được một phần dữ liệu và giảm dần.
- **Trạng thái chia sẻ**: Trạng thái quy trình (đường đi, danh tính, lịch sử tư thế) được duy trì trong bộ nhớ trên mỗi camera worker.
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

## 2. Giai đoạn 1 - Phát hiện người (YOLOv11)

### Mục đích
Phát hiện tất cả những người trong camera frame bằng các bounding box và confidence score.

### Model
- **YOLOv11n** (nano) cho tốc độ hoặc **YOLOv11s** (nhỏ) cho độ chính xác
- Được đào tạo trước về tập dữ liệu COCO (lớp 0 = người)
- Chỉ lọc đến lớp `person` - chúng tôi bỏ qua các lớp COCO khác

### Đầu vào
```python
frame: np.ndarray  # BGR image, shape (H, W, 3)
```
### Đầu ra
```python
@dataclass
class Detection:
    bbox: tuple[float, float, float, float]  # (x1, y1, x2, y2) pixel coords
    confidence: float                          # 0.0 - 1.0
    class_id: int                              # 0 = person
```
### Cấu hình

| Tham số | Mặc định | Mô tả |
|---|---|---|
| `model_size` | `yolov11n` | Biến thể Model (n/s/m) |
| `confidence_threshold` | `0.5` | Confidence phát hiện tối thiểu |
| `iou_threshold` | `0.45` | Ngưỡng NMS IoU |
| `input_size` | `640` | Độ phân giải đầu vào Model |
| `device` | `cuda:0` | Thiết bị suy luận |
| `half_precision` | `True` | Suy luận FP16 về tốc độ |

### Ghi chú thực hiện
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
### Mục tiêu hiệu suất
- ≥25 FPS trên NVIDIA GPU với FP16
- ≥10 FPS trên CPU (dự phòng)

### Nguy hiểm Object Detection (TÙY CHỌN)

Ngoài con người, YOLO có thể phát hiện các vật thể nguy hiểm từ COCO:
- dao (lớp 43)
- Gậy bóng chày (lớp 34)
- kéo (lớp 76)

Lọc các lớp này cùng với những người để phát hiện vũ khí.

---

## 3. Giai đoạn 2 — Multi-Object Tracking (ByteTrack)

### Mục đích
Chỉ định ID track liên tục cho những người được phát hiện trên các khung. Nếu không theo dõi, việc phát hiện mỗi frame sẽ độc lập — chúng tôi không thể biết liệu "người trong khung 1" có phải là "người trong khung 2" hay không.

### Thuật toán: ByteTrack

**Tại sao ByteTrack thay vì DeepSORT?**
- ByteTrack sử dụng confidence phát hiện để liên kết, không cần tính năng ngoại hình
- Nhanh hơn (không trích xuất tính năng theo phát hiện)
- Hiệu suất tốt hơn ở những cảnh đông người
- Đơn giản hơn để thực hiện và duy trì

### Đầu vào
```python
detections: list[Detection]  # From YOLO
```
### Đầu ra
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
### Cấu hình

| Tham số | Mặc định | Mô tả |
|---|---|---|
| `track_thresh` | `0.5` | Ngưỡng liên kết đầu tiên |
| `track_buffer` | `30` | Khung để giữ dấu vết bị mất |
| `match_thresh` | `0.8` | Ngưỡng khớp IoU |
| `max_trajectory_len` | `50` | Điểm lịch sử quỹ đạo tối đa |

### Vòng đời của Track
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
### Tính tốc độ
```python
# Pixel velocity per frame
velocity = (current_center - previous_center) / dt

# Approximate real-world speed requires camera calibration
# For thesis: use pixel velocity as relative speed indicator
```
---

## 4. Giai đoạn 3 — Face Recognition (InsightFace)

### Mục đích
Đối với mỗi người được theo dõi, hãy face detection của họ và xác định xem họ là người đã biết (đã đăng ký) hay chưa biết.

### Giai đoạn phụ

#### 4.1 Nhận diện khuôn mặt (RetinaFace)
- Cắt người bounding box khỏi khung
- Chạy RetinaFace trên vùng bị cắt
- Trích xuất mặt bounding box + 5 điểm mốc

#### 4.2 Bộ lọc chất lượng khuôn mặt
Trước khi chạy nhận dạng, hãy lọc ra những khuôn mặt có chất lượng thấp:
- **Kích thước**: Face bbox phải ≥ 40x40 pixel
- **Mờ**: Phương sai Laplacian < ngưỡng → bỏ qua
- **Góc**: Các mốc trên khuôn mặt biểu thị độ lệch/độ cao quá mức → bỏ qua

#### 4.3 Face Embedding (ArcFace)
- Căn chỉnh khuôn mặt bằng 5 điểm mốc
- Tạo vectơ nhúng 512 chiều
- Chuẩn hóa thành vector đơn vị

#### 4.4 So khớp danh tính
- So sánh việc nhúng với người đã đăng ký database
- Sử dụng cosine similarity
- Ngưỡng: độ tương đồng ≥ 0,5 → trùng khớp, còn lại chưa xác định

### Đầu vào
```python
frame: np.ndarray           # Full frame
tracks: list[Track]         # Tracked persons with bboxes
```
### Đầu ra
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
### Chiến lược thực thi

Face recognition đắt tiền. Nó KHÔNG nên chạy trên mọi frame cho mọi track.

| Kích hoạt | Hành động |
|---|---|
| track mới xuất hiện | Chạy ngay face recognition |
| Track đã được xác định | Bỏ qua 30 frame rồi xác minh lại |
| Track bị mất và được xác nhận lại | Chạy lại nhận dạng |
| Confidence nhận dạng < 0,6 | Chạy lại thường xuyên hơn (cứ sau 10 frame) |

### Luồng đăng ký khuôn mặt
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
### Người đã đăng ký Database Schema

Mỗi người có thể có nhiều khuôn mặt nhúng (góc độ, ánh sáng khác nhau):

```
person_id: 1
person_name: "Nguyen Van A"
embeddings: [emb1, emb2, emb3]  # Average or store all
role: "employee"
```
### Thuật toán so khớp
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

## 5. Giai đoạn 4 — Pose Estimation (MediaPipe)

### Mục đích
Trích xuất các điểm chính của bộ xương cơ thể cho mỗi người được theo dõi. Các điểm chính này được đưa vào action recognition model.

### Model
- **MediaPipe Pose** (BlazePose)
- 33 điểm chính mỗi người
- Bao gồm confidence về khả năng hiển thị trên mỗi điểm chính

### Đầu vào
```python
frame: np.ndarray       # Full frame
tracks: list[Track]     # Person bounding boxes
```
### Đầu ra
```python
@dataclass
class PoseResult:
    track_id: int
    keypoints: np.ndarray           # Shape (33, 3) — x, y, visibility
    normalized_keypoints: np.ndarray # Shape (33, 3) — normalized to [0,1]
```
### Các điểm chính của Action Recognition

| Chỉ mục | Điểm chính | Sử dụng |
|---|---|---|
| 0 | Mũi | Vị trí đầu |
| 12-11 | Vai | Định hướng phần trên cơ thể |
| 13-14 | Khuỷu tay | Chuyển động của cánh tay |
| 15-16 | Cổ tay | Phát hiện cú đấm/tấn công |
| 23-24 | Hông | Phát hiện mùa thu |
| 25-26 | Đầu gối | Dáng đi chạy/đi bộ |
| 27-28 | Mắt cá chân | Tốc độ di chuyển |

### Ghi chú về hiệu suất
MediaPipe được thiết kế dành cho pose estimation dành cho một người. Dành cho nhiều người:
- Cắt từng người được theo dõi và chạy MediaPipe mỗi vụ
- Giới hạn ở 4-5 người được theo dõi hàng đầu trên mỗi frame để duy trì FPS

---

## 6. Giai đoạn 5 — Action Recognition (CNN + LSTM)

### Mục đích
Phân loại hành động mà mỗi người được theo dõi đang thực hiện dựa trên trình tự tư thế tạm thời.

### Ngành kiến ​​​​trúc
```mermaid
graph LR
    A[Pose Sequence 30 frames] --> B[Feature Extraction CNN]
    B --> C[LSTM Temporal Model]
    C --> D[Softmax Classifier]
    D --> E[Action Class + Confidence]
```
### Lớp hành động

| Lớp | Nhãn | Mô tả |
|---|---|---|
| 0 | `walking` | Đi bộ bình thường |
| 1 | `running` | Chuyển động nhanh |
| 2 | `fighting` | Tiếp xúc vật lý hung hãn |
| 3 | `falling` | Người rơi xuống đất |

### Đầu vào
```python
pose_sequence: np.ndarray  # Shape (T, 33, 3) — T frames of keypoints
# T = 30 frames (1 second at 30 FPS)
```
### Đầu ra
```python
@dataclass
class ActionResult:
    track_id: int
    action: str              # "walking", "running", "fighting", "falling"
    confidence: float        # 0.0 - 1.0
    pose_sequence_length: int
```
### Kiến trúc Model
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
### Dữ liệu đào tạo

| Bộ dữ liệu | Lớp học | Sử dụng |
|---|---|---|
| NTU RGB+D | đánh nhau, ngã | Tập dữ liệu hành động chính |
| Tội phạm UCF | chiến đấu | Bổ sung |
| Bản ghi webcam tùy chỉnh | đi bộ, chạy | Chụp trong môi trường luận án |

### Suy luận Sliding Window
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

## 7. Giai đoạn 6 - Công cụ tính điểm bất thường

### Mục đích
Kết hợp đầu ra từ tất cả các giai đoạn AI thành một điểm bất thường thống nhất để xác định xem có nên kích hoạt alert hay không.

### Thiết kế: Dựa trên quy tắc + Kết hợp điểm

Chúng tôi sử dụng cách tiếp cận dựa trên quy tắc thay vì trình anomaly detection đã học được vì:
1. Có thể giải thích được - có thể giải thích *tại sao* alert được kích hoạt
2. Có thể điều chỉnh - các ngưỡng có thể được điều chỉnh mà không cần đào tạo lại
3. Đủ phạm vi luận văn

### Quy tắc bất thường

| ID quy tắc | Tình trạng | Điểm cơ bản | Mức độ nghiêm trọng |
|---|---|---|---|
| `R001` | Đã phát hiện người lạ | 40 | `medium` |
| `R002` | Hành động chiến đấu, sự tự tin > 0,7 | 80 | `critical` |
| `R003` | Người bị ngã, confidence > 0,7 | 70 | `high` |
| `R004` | Chạy trong vùng cấm | 50 | `medium` |
| `R005` | Người vô danh + thời gian ban đêm (22:00-06:00) | 60 | `high` |
| `R006` | Nhiều người chưa biết ( ≥3) | 70 | `high` |
| `R007` | Lảng vảng (cùng khu vực > 5 phút) | 30 | `low` |
| `R008` | Phát hiện vật thể nguy hiểm | 90 | `critical` |

### Tính điểm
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

Để tránh nhấp nháy alert (alert → không có alert → alert trong vài giây):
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
### Giảm dương sai

| Chiến lược | Mô tả |
|---|---|
| Khung xác nhận tối thiểu | Sự bất thường phải tồn tại trong ≥5 frame liên tiếp |
| Thời gian hồi chiêu | Cùng loại dị thường + track → chặn trong 30 giây |
| Trọng số niềm tin | Phát hiện confidence thấp làm giảm điểm cuối cùng |
| Nhận thức về khu vực | Một số quy tắc chỉ áp dụng ở các vùng camera cụ thể |

---

## 8. Phát lại bộ đệm

### Mục đích
Khi phát hiện sự bất thường, hãy lưu video clip chứa bối cảnh event (trước + trong + sau).

### Thiết kế: Frame Buffer hình tròn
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
### Siêu dữ liệu clip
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
### Chiến lược lưu trữ

| Cài đặt | Giá trị | Cơ sở lý luận |
|---|---|---|
| Kích thước bộ đệm | 30 giây | Chụp bối cảnh trước event |
| Clip trước event | 10 giây | Cho thấy những gì đã xảy ra trước đây |
| Clip hậu event | 5 giây | Hiển thị hậu quả |
| Định dạng clip | MP4 (H.264) | Phát lại toàn cầu |
| Độ phân giải clip | Tương tự như đầu vào phát hiện | Không cần chia tỷ lệ bổ sung |
| Giữ chân | 7 ngày | Tự động xóa clip cũ qua cron |
| Dung lượng lưu trữ tối đa | 10 GB | Giới hạn cấu hình |

---

## 9. Pipeline Orchestrator

### Mục đích
Điều phối tất cả các giai đoạn quy trình cho từng camera, quản lý luồng khung, conditional execution và tổng hợp kết quả.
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

## 10. Chiến lược tối ưu hóa

### 10.1 Tối ưu hóa GPU

| Chiến lược | Tác động | Thực hiện |
|---|---|---|
| Suy luận FP16 | ~Tốc độ gấp 2 lần cho YOLO | `model.half()` |
| Suy luận hàng loạt | Sử dụng GPU tốt hơn | Cắt nhiều loại cho khuôn mặt/tư thế |
| Luồng CUDA | Tính toán chồng chéo và truyền dữ liệu | Luồng PyTorch CUDA |
| Xuất khẩu TensorRT | Tốc độ 3-5x cho YOLO | `model.export(format='engine')` (TÙY CHỌN) |

### 10.2 Tối ưu hóa CPU

| Chiến lược | Tác động | Thực hiện |
|---|---|---|
| Frame skipping | Tăng FPS theo tỷ lệ | Xử lý mọi frame thứ N |
| Chia tỷ lệ độ phân giải | Tăng tốc độ bậc hai | Thay đổi kích thước thành 640px trước khi phát hiện |
| Xử lý ROI | Bỏ qua các vùng trống | Chỉ chạy mặt/tạo dáng trên người |

### 10.3 Tối ưu hóa bộ nhớ

| Chiến lược | Tác động | Thực hiện |
|---|---|---|
| Nén Frame buffer | ~Giảm bộ nhớ 5x | Lưu trữ các khung nén JPEG trong replay buffer |
| Dọn dẹp theo dõi | Ngăn chặn rò rỉ bộ nhớ | Xóa trạng thái cho các bản nhạc đã xóa |
| Đặt giới hạn bộ đệm | Bộ nhớ bị giới hạn | `deque(maxlen=30)` mỗi track |
| GC định kỳ | Ngăn chặn sự phân mảnh | `gc.collect()` cứ sau 1000 frame |

### 10.4 Tóm tắt tối ưu hóa Pipeline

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
