# TIÊU CHUẨN MÃ HÓA

## 1. Nguyên tắc chung

1. **Dễ đọc hơn là thông minh** — Mã được đọc nhiều hơn là viết.
2. **Rõ ràng hơn ẩn** — Nhập gợi ý, xóa tên biến, không có số ma thuật.
3. **Trách nhiệm duy nhất** — Mỗi hàm/lớp thực hiện tốt một việc.
4. **KHÔ, nhưng không phải trả giá bằng sự rõ ràng** — Việc sao chép có thể được chấp nhận nếu giải pháp thay thế là sự trừu tượng không rõ ràng.
5. **Thất bại nhanh** — Xác thực đầu vào sớm, đưa ra các lỗi có ý nghĩa.

---

## 2. Python (Backend + AI)

### 2.1 Quy ước đặt tên

| Yếu tố | Công ước | Ví dụ |
|---|---|---|
| Tệp/mô-đun | `snake_case` | `camera_worker.py` |
| Lớp học | `PascalCase` | `CameraWorker` |
| Chức năng | `snake_case` | `process_frame()` |
| Biến | `snake_case` | `frame_count` |
| Hằng số | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Riêng tư | Tiền tố `_` | `_internal_state` |
| Nhập bí danh | `PascalCase` | `DetectionList = list[Detection]` |

### 2.2 Gợi ý loại

**Tất cả các hàm phải có gợi ý loại.** Không có ngoại lệ.
```python
# ✅ Good
def process_frame(frame: np.ndarray, timestamp: float) -> list[Detection]:
    ...

# ❌ Bad
def process_frame(frame, timestamp):
    ...
```
Sử dụng `from __future__ import annotations` để tham khảo chuyển tiếp.

### 2.3 Lớp dữ liệu cho cấu trúc dữ liệu
```python
# ✅ Good — Clear, typed, immutable-friendly
@dataclass
class Detection:
    bbox: tuple[float, float, float, float]
    confidence: float
    class_id: int

# ❌ Bad — Magic dict keys, no type safety
detection = {"bbox": [1, 2, 3, 4], "conf": 0.9}
```
### 2.4 Quy tắc không đồng bộ (FastAPI)

- **Trình xử lý tuyến đường**: Luôn `async def`
- **Thao tác Database**: Luôn sử dụng SQLAlchemy không đồng bộ
- **Suy luận AI gắn với CPU**: Chạy trong nhóm luồng thông qua `asyncio.to_thread()` hoặc sử dụng quy trình worker riêng biệt
- **Không bao giờ chặn vòng lặp event**: Không có `time.sleep()`, sử dụng `asyncio.sleep()`
```python
# ✅ Good
@router.get("/cameras")
async def list_cameras(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(Camera))
    return result.scalars().all()

# ❌ Bad — Blocking I/O in async handler
@router.get("/cameras")
async def list_cameras():
    result = db_session.query(Camera).all()  # Blocking!
    return result
```
### 2.5 Xử lý lỗi
```python
# Use specific exceptions, not bare except
try:
    result = model.predict(frame)
except ModelLoadError as e:
    logger.error(f"Model failed to load: {e}")
    raise
except Exception as e:
    logger.exception(f"Unexpected error in prediction")
    raise HTTPException(status_code=500, detail="Internal prediction error")

# Never silently swallow exceptions
# ❌ Bad
try:
    risky_operation()
except:
    pass
```
### 2.6 Quy ước ghi nhật ký
```python
import logging

logger = logging.getLogger(__name__)

# Use appropriate levels
logger.debug("Processing frame %d", frame_count)           # Verbose debug
logger.info("Camera %d started successfully", camera_id)    # Normal operations
logger.warning("Face quality too low, skipping: %s", quality) # Degraded but ok
logger.error("Failed to connect to camera: %s", error)      # Errors that need attention
logger.critical("GPU out of memory, shutting down")          # System failure

# Use structured data, not f-strings in logger calls
# ✅ Good — lazy formatting
logger.info("Detection completed: persons=%d, fps=%.1f", count, fps)

# ❌ Bad — eager f-string (formats even if log level disabled)
logger.debug(f"Detection completed: persons={count}, fps={fps}")
```
### 2.7 Nhập khẩu
```python
# Standard library
import os
import logging
from datetime import datetime
from dataclasses import dataclass

# Third-party
import numpy as np
import cv2
from fastapi import FastAPI, HTTPException
from sqlalchemy import select

# Local
from app.models.camera import Camera
from app.schemas.camera import CameraCreate
from app.services.camera_service import CameraService
```
Thứ tự: stdlib → bên thứ ba → cục bộ, cách nhau bằng dòng trống.

### 2.8 Chuỗi tài liệu
```python
def match_face(
    embedding: np.ndarray,
    enrolled: list[PersonEmbedding],
    threshold: float = 0.5
) -> FaceResult:
    """Match a face embedding against enrolled persons.

    Compares the input embedding with all enrolled person embeddings
    using cosine similarity. Returns the best match if above threshold.

    Args:
        embedding: 512-dimensional face embedding vector.
        enrolled: List of enrolled person embeddings to compare against.
        threshold: Minimum cosine similarity for a positive match.

    Returns:
        FaceResult with matched person info, or unknown if no match.

    Raises:
        ValueError: If embedding dimension is not 512.
    """
```
---

## 3. JavaScript / React (Frontend)

### 3.1 Quy ước đặt tên

| Yếu tố | Công ước | Ví dụ |
|---|---|---|
| Tệp (thành phần) | `PascalCase.jsx` | `CameraCard.jsx` |
| Tệp (utils/hook) | `camelCase.js` | `useAlertStore.js` |
| Linh kiện | `PascalCase` | `CameraGrid` |
| Chức năng | `camelCase` | `handleClick()` |
| Biến | `camelCase` | `alertCount` |
| Hằng số | `UPPER_SNAKE_CASE` | `MAX_CAMERAS` |
| Lớp CSS | Tiện ích Tailwind | `bg-slate-800 p-4` |
| Móc tùy chỉnh | Tiền tố `use` | `useWebSocket()` |

### 3.2 Cấu trúc thành phần
```jsx
// Standard component template
import { useState, useEffect, memo } from 'react';

// 1. Component definition
function AlertCard({ alert, onAcknowledge, onResolve }) {
  // 2. Hooks first
  const [expanded, setExpanded] = useState(false);

  // 3. Derived state
  const isActive = alert.status === 'active';
  const severityColor = SEVERITY_COLORS[alert.severity];

  // 4. Effects
  useEffect(() => {
    // Side effects
  }, [alert.id]);

  // 5. Handlers
  const handleAcknowledge = () => {
    onAcknowledge(alert.id);
  };

  // 6. Render
  return (
    <div className={`rounded-lg border p-4 ${severityColor}`}>
      <h3>{alert.title}</h3>
      {/* ... */}
    </div>
  );
}

// 7. Memoize if component receives stable props and renders frequently
export default memo(AlertCard);
```
### 3.3 Xác thực đạo cụ

Sử dụng JSDoc hoặc PropTypes cho các thành phần chính:
```jsx
/**
 * @param {Object} props
 * @param {number} props.cameraId - Camera identifier
 * @param {boolean} [props.showOverlay=true] - Show detection overlay
 * @param {function} [props.onError] - Error callback
 */
function CameraPlayer({ cameraId, showOverlay = true, onError }) {
  // ...
}
```
### 3.4 Giới hạn kích thước tệp

- Thành phần: ****< 200 dòng**. Nếu lớn hơn thì chia thành các thành phần phụ.
- Lưu trữ file: ****< 150 dòng**. Nếu lớn hơn thì chia thành các cửa hàng tên miền.
- File tiện ích: **< 100 dòng**.

---

## 4. Quy tắc kiến trúc sạch

### 4.1 Tách lớp Backend

```
Router (HTTP layer) → Service (Business logic) → Model (Data access)
```
- **Bộ định tuyến** xử lý yêu cầu/phản hồi HTTP. Không có logic kinh doanh.
- **Dịch vụ** thực hiện các quy tắc kinh doanh. Không có khái niệm HTTP.
- **Mô hình** xác định cấu trúc dữ liệu. Không có quy tắc kinh doanh.
```python
# ✅ Good — Router delegates to service
@router.post("/cameras")
async def create_camera(data: CameraCreate, db: AsyncSession = Depends(get_db)):
    camera = await camera_service.create(db, data)
    return {"status": "success", "data": camera}

# ❌ Bad — Business logic in router
@router.post("/cameras")
async def create_camera(data: CameraCreate, db: AsyncSession = Depends(get_db)):
    existing = await db.execute(select(Camera).where(Camera.name == data.name))
    if existing.scalar():
        raise HTTPException(409, "Camera name already exists")
    camera = Camera(**data.dict())
    db.add(camera)
    await db.commit()
    return camera
```
### 4.2 Tách AI Pipeline

```
Camera Worker → Pipeline Orchestrator → Individual AI Modules → Publisher
```
- Mỗi mô-đun AI (máy dò, máy theo dõi, khuôn mặt, tư thế, hành động) đều độc lập
- Các mô-đun giao tiếp thông qua các hợp đồng lớp dữ liệu được xác định
- Soạn thảo thứ tự thực hiện và logic điều kiện

---

## 5. Linting & Định dạng

### 5.1 Python

| Công cụ | Cấu hình | Mục đích |
|---|---|---|
| `ruff` | `ruff.toml` | Kẻ nói dối nhanh (thay thế Flake8, isort) |
| `black` | `pyproject.toml` | Trình định dạng mã |
| `mypy` | `mypy.ini` | Kiểm tra kiểu |

**ruff.toml:**
```toml
line-length = 100
target-version = "py311"

[lint]
select = ["E", "F", "W", "I", "N", "UP"]
ignore = ["E501"]  # Line length handled by formatter
```
**pyproject.toml (màu đen):**
```toml
[tool.black]
line-length = 100
target-version = ["py311"]
```
### 5.2 JavaScript

| Công cụ | Cấu hình | Mục đích |
|---|---|---|
| ESLint | `.eslintrc.cjs` | Lining |
| Đẹp hơn | `.prettierrc` | Định dạng |

**.prettierrc:**
```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "tabWidth": 2,
  "printWidth": 100
}
```
---

## 6. Tin nhắn cam kết Git

### Định dạng

```
<type>(<scope>): <subject>

<body>
```
### Các loại

| Loại | Cách sử dụng |
|---|---|
| `feat` | Tính năng mới |
| `fix` | Sửa lỗi |
| `refactor` | Tái cấu trúc mã (không thay đổi tính năng) |
| `docs` | Tài liệu |
| `style` | Định dạng, không thay đổi mã |
| `test` | Kiểm tra |
| `chore` | Xây dựng, CI, phụ thuộc |
| `perf` | Cải thiện hiệu suất |

### Ví dụ

```
feat(ai): add ByteTrack multi-object tracking
fix(backend): resolve WebSocket reconnection memory leak
refactor(frontend): extract CameraPlayer from CameraCard
docs: update API specification with alert endpoints
chore: upgrade ultralytics to v8.1.0
```
---

## 7. Quản lý cấu hình

### 7.1 Biến môi trường
```bash
# .env.example

# Database
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/surveillance
DATABASE_ECHO=false

# Redis
REDIS_URL=redis://localhost:6379/0

# AI Worker
AI_DEVICE=cuda:0
AI_CONFIDENCE_THRESHOLD=0.5
AI_MODEL_PATH=ai/models/yolov11n.pt
AI_FACE_THRESHOLD=0.5
AI_MAX_PERSONS=10

# Backend
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000
BACKEND_CORS_ORIGINS=http://localhost:5173

# Storage
STORAGE_CLIPS_PATH=storage/clips
STORAGE_SNAPSHOTS_PATH=storage/snapshots
STORAGE_MAX_GB=10
STORAGE_RETENTION_DAYS=7

# Logging
LOG_LEVEL=INFO
LOG_FORMAT=json
```
### 7.2 Các lớp cấu hình
```python
# backend/app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    backend_host: str = "0.0.0.0"
    backend_port: int = 8000
    cors_origins: list[str] = ["http://localhost:5173"]
    log_level: str = "INFO"

    class Config:
        env_file = ".env"

settings = Settings()
```
**Quy tắc: Không bao giờ cam kết các tệp `.env`. Luôn cung cấp `.env.example`.**
