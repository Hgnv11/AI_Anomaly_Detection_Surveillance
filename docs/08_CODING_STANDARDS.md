# CODING STANDARDS

## 1. General Principles

1. **Readability over cleverness** — Code is read far more than it is written.
2. **Explicit over implicit** — Type hints, clear variable names, no magic numbers.
3. **Single Responsibility** — Each function/class does one thing well.
4. **DRY, but not at the cost of clarity** — Duplication is acceptable if the alternative is unclear abstraction.
5. **Fail fast** — Validate inputs early, raise meaningful errors.

---

## 2. Python (Backend + AI)

### 2.1 Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Files/modules | `snake_case` | `camera_worker.py` |
| Classes | `PascalCase` | `CameraWorker` |
| Functions | `snake_case` | `process_frame()` |
| Variables | `snake_case` | `frame_count` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Private | Prefix `_` | `_internal_state` |
| Type aliases | `PascalCase` | `DetectionList = list[Detection]` |

### 2.2 Type Hints

**All functions must have type hints.** No exceptions.

```python
# ✅ Good
def process_frame(frame: np.ndarray, timestamp: float) -> list[Detection]:
    ...

# ❌ Bad
def process_frame(frame, timestamp):
    ...
```

Use `from __future__ import annotations` for forward references.

### 2.3 Dataclasses for Data Structures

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

### 2.4 Async Rules (FastAPI)

- **Route handlers**: Always `async def`
- **Database operations**: Always use async SQLAlchemy
- **CPU-bound AI inference**: Run in thread pool via `asyncio.to_thread()` or use separate worker process
- **Never block the event loop**: No `time.sleep()`, use `asyncio.sleep()`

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

### 2.5 Error Handling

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

### 2.6 Logging Conventions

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

### 2.7 Imports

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

Order: stdlib → third-party → local, separated by blank lines.

### 2.8 Docstrings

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

### 3.1 Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Files (components) | `PascalCase.jsx` | `CameraCard.jsx` |
| Files (utils/hooks) | `camelCase.js` | `useAlertStore.js` |
| Components | `PascalCase` | `CameraGrid` |
| Functions | `camelCase` | `handleClick()` |
| Variables | `camelCase` | `alertCount` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_CAMERAS` |
| CSS classes | Tailwind utilities | `bg-slate-800 p-4` |
| Custom hooks | `use` prefix | `useWebSocket()` |

### 3.2 Component Structure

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

### 3.3 Props Validation

Use JSDoc or PropTypes for key components:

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

### 3.4 File Size Limit

- Components: **< 200 lines**. If larger, break into sub-components.
- Store files: **< 150 lines**. If larger, split into domain stores.
- Utility files: **< 100 lines**.

---

## 4. Clean Architecture Rules

### 4.1 Backend Layer Separation

```
Router (HTTP layer) → Service (Business logic) → Model (Data access)
```

- **Routers** handle HTTP request/response. No business logic.
- **Services** implement business rules. No HTTP concepts.
- **Models** define data structure. No business rules.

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

### 4.2 AI Pipeline Separation

```
Camera Worker → Pipeline Orchestrator → Individual AI Modules → Publisher
```

- Each AI module (detector, tracker, face, pose, action) is independent
- Modules communicate via defined dataclass contracts
- Orchestrator coordinates execution order and conditional logic

---

## 5. Linting & Formatting

### 5.1 Python

| Tool | Config | Purpose |
|---|---|---|
| `ruff` | `ruff.toml` | Fast linter (replaces flake8, isort) |
| `black` | `pyproject.toml` | Code formatter |
| `mypy` | `mypy.ini` | Type checking |

**ruff.toml:**
```toml
line-length = 100
target-version = "py311"

[lint]
select = ["E", "F", "W", "I", "N", "UP"]
ignore = ["E501"]  # Line length handled by formatter
```

**pyproject.toml (black):**
```toml
[tool.black]
line-length = 100
target-version = ["py311"]
```

### 5.2 JavaScript

| Tool | Config | Purpose |
|---|---|---|
| ESLint | `.eslintrc.cjs` | Linting |
| Prettier | `.prettierrc` | Formatting |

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

## 6. Git Commit Messages

### Format

```
<type>(<scope>): <subject>

<body>
```

### Types

| Type | Usage |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code refactoring (no feature change) |
| `docs` | Documentation |
| `style` | Formatting, no code change |
| `test` | Tests |
| `chore` | Build, CI, dependencies |
| `perf` | Performance improvement |

### Examples

```
feat(ai): add ByteTrack multi-object tracking
fix(backend): resolve WebSocket reconnection memory leak
refactor(frontend): extract CameraPlayer from CameraCard
docs: update API specification with alert endpoints
chore: upgrade ultralytics to v8.1.0
```

---

## 7. Configuration Management

### 7.1 Environment Variables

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

### 7.2 Config Classes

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

**Rule: Never commit `.env` files. Always provide `.env.example`.**
