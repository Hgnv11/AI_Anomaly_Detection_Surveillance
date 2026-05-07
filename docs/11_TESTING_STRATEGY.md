# TESTING STRATEGY

## 1. Testing Philosophy

For a thesis project, testing should focus on **confidence, not coverage metrics**. We test the things that are most likely to break and most costly when they do.

### Testing Priorities

| Priority | What to Test | Why |
|---|---|---|
| 🔴 Critical | API endpoints return correct responses | Breaks frontend integration |
| 🔴 Critical | AI pipeline produces valid output format | Breaks entire downstream flow |
| 🟡 Important | Database operations (CRUD) | Data integrity |
| 🟡 Important | WebSocket message format | Breaks real-time features |
| 🟢 Nice-to-have | Frontend component rendering | Visual bugs are low-impact |
| 🟢 Nice-to-have | Edge cases in anomaly rules | Fine-tuning, not correctness |

---

## 2. Backend Tests (pytest)

### 2.1 Setup

```bash
# backend/requirements-test.txt
pytest
pytest-asyncio
httpx        # Async HTTP test client for FastAPI
pytest-cov
factory-boy  # Test data factories
```

### 2.2 Test Structure

```
backend/
├── tests/
│   ├── conftest.py          # Shared fixtures
│   ├── test_cameras.py      # Camera API tests
│   ├── test_events.py       # Event API tests
│   ├── test_alerts.py       # Alert API tests
│   ├── test_persons.py      # Person API tests
│   └── test_services/       # Business logic tests
│       ├── test_camera_service.py
│       ├── test_alert_service.py
│       └── test_event_service.py
```

### 2.3 Test Fixtures

```python
# backend/tests/conftest.py
import pytest
import pytest_asyncio
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from app.main import app
from app.database import Base, get_db

TEST_DATABASE_URL = "sqlite+aiosqlite:///./test.db"

@pytest_asyncio.fixture
async def db_session():
    engine = create_async_engine(TEST_DATABASE_URL)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    async with AsyncSession(engine) as session:
        yield session
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()

@pytest_asyncio.fixture
async def client(db_session):
    async def override_get_db():
        yield db_session
    
    app.dependency_overrides[get_db] = override_get_db
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client
    app.dependency_overrides.clear()
```

### 2.4 API Test Examples

```python
# backend/tests/test_cameras.py
import pytest

@pytest.mark.asyncio
async def test_create_camera(client):
    response = await client.post("/api/cameras", json={
        "name": "Test Camera",
        "source_type": "webcam",
        "source_index": 0,
        "location": "Test Location"
    })
    assert response.status_code == 201
    data = response.json()["data"]
    assert data["name"] == "Test Camera"
    assert data["status"] == "offline"
    assert data["id"] is not None

@pytest.mark.asyncio
async def test_list_cameras(client):
    # Create test cameras
    await client.post("/api/cameras", json={"name": "Cam 1", "source_type": "webcam"})
    await client.post("/api/cameras", json={"name": "Cam 2", "source_type": "rtsp", "rtsp_url": "rtsp://test"})
    
    response = await client.get("/api/cameras")
    assert response.status_code == 200
    data = response.json()["data"]
    assert len(data) == 2

@pytest.mark.asyncio
async def test_get_camera_not_found(client):
    response = await client.get("/api/cameras/999")
    assert response.status_code == 404

@pytest.mark.asyncio
async def test_delete_camera(client):
    create = await client.post("/api/cameras", json={"name": "Temp", "source_type": "webcam"})
    camera_id = create.json()["data"]["id"]
    
    response = await client.delete(f"/api/cameras/{camera_id}")
    assert response.status_code == 204
    
    get_response = await client.get(f"/api/cameras/{camera_id}")
    assert get_response.status_code == 404
```

```python
# backend/tests/test_alerts.py
import pytest

@pytest.mark.asyncio
async def test_acknowledge_alert(client, db_session):
    # Create camera and alert first
    cam = await client.post("/api/cameras", json={"name": "Cam", "source_type": "webcam"})
    camera_id = cam.json()["data"]["id"]
    
    # Seed an alert directly
    # ...
    
    response = await client.patch(f"/api/alerts/{alert_id}/acknowledge", json={
        "acknowledged_by": "admin"
    })
    assert response.status_code == 200
    assert response.json()["data"]["status"] == "acknowledged"

@pytest.mark.asyncio
async def test_alert_lifecycle(client):
    """Test full alert lifecycle: active → acknowledged → resolved."""
    # Create alert
    # Acknowledge
    # Resolve
    # Verify final status
    pass
```

### 2.5 Service Layer Tests

```python
# backend/tests/test_services/test_alert_service.py
import pytest
from app.services.alert_service import AlertService

@pytest.mark.asyncio
async def test_create_alert_from_anomaly(db_session):
    service = AlertService()
    
    anomaly_data = {
        "camera_id": 1,
        "anomaly_score": 85.0,
        "severity": "critical",
        "triggered_rules": ["R002"],
        "description": "Fighting detected"
    }
    
    alert = await service.create_from_anomaly(db_session, anomaly_data)
    
    assert alert.severity == "critical"
    assert alert.status == "active"
    assert alert.anomaly_score == 85.0

@pytest.mark.asyncio
async def test_deduplication(db_session):
    """Same anomaly within 30s should not create duplicate alert."""
    service = AlertService()
    
    alert1 = await service.create_from_anomaly(db_session, anomaly_data)
    alert2 = await service.create_from_anomaly(db_session, anomaly_data)
    
    assert alert2 is None  # Should be suppressed
```

### 2.6 Running Backend Tests

```bash
cd backend
pytest tests/ -v
pytest tests/ -v --cov=app --cov-report=html
pytest tests/test_cameras.py -v  # Single file
```

---

## 3. AI Pipeline Tests

### 3.1 Unit Tests for AI Modules

```python
# ai/tests/test_detector.py
import numpy as np
import pytest
from ai.detector.yolo_detector import YOLODetector

@pytest.fixture
def detector():
    return YOLODetector(model_path="models/yolov11n.pt", device="cpu")

def test_detect_returns_list(detector):
    frame = np.random.randint(0, 255, (480, 640, 3), dtype=np.uint8)
    detections = detector.detect(frame)
    assert isinstance(detections, list)

def test_detection_has_required_fields(detector):
    frame = np.random.randint(0, 255, (480, 640, 3), dtype=np.uint8)
    detections = detector.detect(frame)
    
    for det in detections:
        assert hasattr(det, 'bbox')
        assert hasattr(det, 'confidence')
        assert hasattr(det, 'class_id')
        assert len(det.bbox) == 4
        assert 0.0 <= det.confidence <= 1.0

def test_empty_frame(detector):
    """Black frame should return empty or minimal detections."""
    frame = np.zeros((480, 640, 3), dtype=np.uint8)
    detections = detector.detect(frame)
    assert isinstance(detections, list)

def test_confidence_threshold(detector):
    """All detections should be above threshold."""
    frame = np.random.randint(0, 255, (480, 640, 3), dtype=np.uint8)
    detections = detector.detect(frame)
    
    for det in detections:
        assert det.confidence >= detector.conf_thresh
```

### 3.2 Integration Test for Pipeline

```python
# ai/tests/test_pipeline.py
import numpy as np
from ai.pipeline.orchestrator import PipelineOrchestrator

def test_pipeline_end_to_end():
    """Full pipeline processes a frame and produces valid output."""
    pipeline = PipelineOrchestrator(camera_id=1, device="cpu")
    
    frame = np.random.randint(0, 255, (480, 640, 3), dtype=np.uint8)
    result = pipeline.process_frame(frame, timestamp=1.0)
    
    assert result is not None
    assert hasattr(result, 'tracks')
    assert hasattr(result, 'anomaly')
    assert isinstance(result.tracks, list)

def test_pipeline_handles_no_detections():
    """Pipeline gracefully handles frames with no persons."""
    pipeline = PipelineOrchestrator(camera_id=1, device="cpu")
    
    # Black frame → likely no detections
    frame = np.zeros((480, 640, 3), dtype=np.uint8)
    result = pipeline.process_frame(frame, timestamp=1.0)
    
    assert result is not None
    assert len(result.tracks) == 0
    assert result.anomaly.score == 0
```

### 3.3 Anomaly Engine Tests

```python
# ai/tests/test_anomaly_engine.py
from ai.anomaly.anomaly_engine import AnomalyEngine, PipelineContext

def test_unknown_person_triggers_alert():
    engine = AnomalyEngine()
    context = PipelineContext(
        tracks=[MockTrack(track_id=1)],
        faces={1: MockFaceResult(is_known=False)},
        actions={},
        timestamp=1.0,
        camera_id=1
    )
    result = engine.evaluate(context)
    assert result.score > 0
    assert "R001" in result.triggered_rules

def test_fighting_triggers_critical():
    engine = AnomalyEngine()
    context = PipelineContext(
        tracks=[MockTrack(track_id=1)],
        faces={},
        actions={1: MockActionResult(action="fighting", confidence=0.85)},
        timestamp=1.0,
        camera_id=1
    )
    result = engine.evaluate(context)
    assert result.severity == "critical"

def test_no_anomaly_for_known_person_walking():
    engine = AnomalyEngine()
    context = PipelineContext(
        tracks=[MockTrack(track_id=1)],
        faces={1: MockFaceResult(is_known=True, person_name="Nguyen Van A")},
        actions={1: MockActionResult(action="walking", confidence=0.95)},
        timestamp=1.0,
        camera_id=1
    )
    result = engine.evaluate(context)
    assert result.score == 0
    assert result.severity == "none"
```

---

## 4. FPS Benchmark Tests

### 4.1 Benchmark Script

```python
# scripts/benchmark.py
"""Benchmark AI pipeline FPS on various configurations."""

import time
import numpy as np
from ai.pipeline.orchestrator import PipelineOrchestrator

def benchmark_pipeline(device: str, num_frames: int = 300, resolution: tuple = (640, 480)):
    pipeline = PipelineOrchestrator(camera_id=1, device=device)
    
    # Warm up (first few frames are slower due to model loading)
    dummy = np.random.randint(0, 255, (*resolution, 3), dtype=np.uint8)
    for _ in range(10):
        pipeline.process_frame(dummy, time.time())
    
    # Benchmark
    frame_times = []
    for i in range(num_frames):
        frame = np.random.randint(0, 255, (*resolution, 3), dtype=np.uint8)
        start = time.perf_counter()
        pipeline.process_frame(frame, time.time())
        elapsed = time.perf_counter() - start
        frame_times.append(elapsed)
    
    avg_time = sum(frame_times) / len(frame_times)
    fps = 1.0 / avg_time
    p95_time = sorted(frame_times)[int(0.95 * len(frame_times))]
    
    print(f"Device: {device}")
    print(f"Resolution: {resolution}")
    print(f"Frames: {num_frames}")
    print(f"Average FPS: {fps:.1f}")
    print(f"Average frame time: {avg_time*1000:.1f}ms")
    print(f"P95 frame time: {p95_time*1000:.1f}ms")
    print(f"Min FPS: {1.0/max(frame_times):.1f}")

if __name__ == "__main__":
    print("=" * 50)
    print("GPU Benchmark")
    benchmark_pipeline("cuda:0", resolution=(640, 480))
    
    print("\n" + "=" * 50)
    print("CPU Benchmark")
    benchmark_pipeline("cpu", num_frames=100, resolution=(640, 480))
```

### 4.2 Expected Results

| Config | Target | Acceptable |
|---|---|---|
| GPU (RTX 3060) + 640px | ≥25 FPS | ≥15 FPS |
| GPU (GTX 1060) + 640px | ≥15 FPS | ≥10 FPS |
| CPU + 640px | ≥5 FPS | ≥3 FPS |
| GPU + 1080p | ≥15 FPS | ≥10 FPS |

---

## 5. Stress Testing

### 5.1 Multi-Camera Load Test

```python
# scripts/stress_test.py
"""Test system under multi-camera load."""

import asyncio
import time
from ai.camera.camera_worker import CameraWorker

async def stress_test(num_cameras: int, duration_seconds: int):
    workers = []
    for i in range(num_cameras):
        worker = CameraWorker(camera_id=i, source=0)  # All use webcam 0
        workers.append(worker)
    
    start = time.time()
    tasks = [w.run_for(duration_seconds) for w in workers]
    results = await asyncio.gather(*tasks)
    
    for i, result in enumerate(results):
        print(f"Camera {i}: {result.avg_fps:.1f} FPS, {result.dropped_frames} dropped")
    
    total_fps = sum(r.avg_fps for r in results)
    print(f"\nTotal system FPS: {total_fps:.1f}")
    print(f"Per-camera average: {total_fps/num_cameras:.1f}")

# Run
asyncio.run(stress_test(num_cameras=4, duration_seconds=60))
```

### 5.2 API Load Test

```python
# scripts/api_stress.py
"""Simple API load test."""

import asyncio
import time
import httpx

async def load_test(url: str, num_requests: int, concurrency: int):
    semaphore = asyncio.Semaphore(concurrency)
    latencies = []
    errors = 0
    
    async def make_request():
        nonlocal errors
        async with semaphore:
            try:
                start = time.perf_counter()
                async with httpx.AsyncClient() as client:
                    response = await client.get(url)
                elapsed = time.perf_counter() - start
                latencies.append(elapsed)
                if response.status_code != 200:
                    errors += 1
            except Exception:
                errors += 1
    
    start = time.time()
    tasks = [make_request() for _ in range(num_requests)]
    await asyncio.gather(*tasks)
    total_time = time.time() - start
    
    print(f"Requests: {num_requests}")
    print(f"Concurrency: {concurrency}")
    print(f"Total time: {total_time:.1f}s")
    print(f"RPS: {num_requests/total_time:.1f}")
    print(f"Avg latency: {sum(latencies)/len(latencies)*1000:.1f}ms")
    print(f"P95 latency: {sorted(latencies)[int(0.95*len(latencies))]*1000:.1f}ms")
    print(f"Errors: {errors}")

asyncio.run(load_test("http://localhost:8000/api/cameras", 1000, 50))
```

---

## 6. Anomaly Validation

### 6.1 Scenario-Based Testing

| Scenario | Input | Expected Output |
|---|---|---|
| Known person walking | Enrolled face + walking pose | Score 0, no alert |
| Unknown person standing | Unknown face + standing | Score 40, medium alert |
| Unknown person at night | Unknown face + 3AM timestamp | Score 60, high alert |
| Two persons fighting | Fighting action, confidence 0.8 | Score 80, critical alert |
| Person falling | Fall action, confidence 0.75 | Score 70, critical alert |
| Known person running | Enrolled face + running | Score 0, no alert |
| Multiple unknowns | 3+ unknown faces | Score 70, high alert |

### 6.2 Test with Recorded Video

```python
# scripts/test_with_video.py
"""Run pipeline on pre-recorded test videos."""

import cv2
from ai.pipeline.orchestrator import PipelineOrchestrator

def test_video(video_path: str, expected_events: list):
    pipeline = PipelineOrchestrator(camera_id=0, device="cuda:0")
    cap = cv2.VideoCapture(video_path)
    
    detected_events = []
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
        
        result = pipeline.process_frame(frame, cap.get(cv2.CAP_PROP_POS_MSEC) / 1000)
        
        if result.anomaly.score > 0:
            detected_events.append({
                "type": result.anomaly.triggered_rules,
                "score": result.anomaly.score,
                "severity": result.anomaly.severity
            })
    
    cap.release()
    
    # Compare with expected
    for expected in expected_events:
        matched = any(
            expected["type"] in e["type"] for e in detected_events
        )
        status = "✅" if matched else "❌"
        print(f"{status} Expected: {expected['type']}")
    
    print(f"\nTotal events detected: {len(detected_events)}")

# Usage
test_video("datasets/test/fight_clip.mp4", [{"type": "R002"}])
test_video("datasets/test/normal_walking.mp4", [])  # Expect no events
```

---

## 7. Running All Tests

```bash
# Backend tests
cd backend && pytest tests/ -v --cov=app

# AI pipeline tests
cd ai && pytest tests/ -v

# Benchmark
python scripts/benchmark.py

# Full integration (requires Docker)
docker compose up -d
python scripts/api_stress.py
python scripts/test_with_video.py
```

### CI/CD Integration (OPTIONAL)

```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install -r backend/requirements.txt -r backend/requirements-test.txt
      - run: cd backend && pytest tests/ -v
  
  ai-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install -r ai/requirements.txt
      - run: cd ai && pytest tests/ -v
```
