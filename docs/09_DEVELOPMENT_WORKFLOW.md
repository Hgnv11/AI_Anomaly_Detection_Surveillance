# DEVELOPMENT WORKFLOW

## 1. Git Workflow

### Branching Strategy: GitHub Flow (Simplified)

For a thesis project with 1-2 developers, we use a simplified GitHub Flow:

```mermaid
gitgraph
    commit id: "Initial setup"
    branch feature/camera-capture
    commit id: "Add camera worker"
    commit id: "Add RTSP support"
    checkout main
    merge feature/camera-capture id: "Merge camera"
    branch feature/yolo-detection
    commit id: "Add YOLO detector"
    commit id: "Add bounding box drawing"
    checkout main
    merge feature/yolo-detection id: "Merge YOLO"
    branch feature/dashboard-layout
    commit id: "Add sidebar layout"
    commit id: "Add camera grid"
    checkout main
    merge feature/dashboard-layout id: "Merge dashboard"
```

### Branch Naming

```
feature/<stage>-<description>    # New feature
fix/<description>                # Bug fix
refactor/<description>           # Code refactoring
docs/<description>               # Documentation
```

**Examples:**
```
feature/stage1-camera-capture
feature/stage2-fastapi-setup
feature/stage5-yolo-detection
fix/websocket-reconnect
refactor/pipeline-orchestrator
docs/api-specification
```

---

## 2. Feature Development Flow

### Step-by-step Process

```mermaid
graph TD
    A[1. Create branch from main] --> B[2. Implement feature]
    B --> C[3. Write/update tests]
    C --> D[4. Test locally]
    D --> E{Tests pass?}
    E -->|No| B
    E -->|Yes| F[5. Self-review code]
    F --> G[6. Commit with conventional message]
    G --> H[7. Push to remote]
    H --> I[8. Create Pull Request]
    I --> J[9. Review checklist]
    J --> K[10. Merge to main]
    K --> L[11. Delete branch]
```

### Detailed Steps

#### 1. Create Branch
```bash
git checkout main
git pull origin main
git checkout -b feature/stage5-yolo-detection
```

#### 2. Implement Feature
- Follow the stage tasks from `docs/stage_X.txt`
- Follow coding standards from `docs/08_CODING_STANDARDS.md`
- Commit frequently with meaningful messages

#### 3. Commit Convention
```bash
# Atomic commits — each commit is one logical change
git add ai/detector/yolo_detector.py
git commit -m "feat(ai): implement YOLOv11 person detector"

git add ai/utils/drawing.py
git commit -m "feat(ai): add bounding box drawing utility"

# Don't do this:
git add .
git commit -m "added stuff"
```

#### 4. Push and Merge
```bash
git push origin feature/stage5-yolo-detection

# If solo developer, merge directly:
git checkout main
git merge feature/stage5-yolo-detection
git push origin main
git branch -d feature/stage5-yolo-detection
```

---

## 3. Pull Request Checklist

When creating a PR (even for self-review), verify:

### Code Quality
- [ ] Code follows naming conventions
- [ ] Type hints on all Python functions
- [ ] No commented-out code
- [ ] No `print()` statements (use `logger`)
- [ ] No hardcoded values (use config/constants)
- [ ] Error handling for external operations (DB, network, file I/O)

### Functionality
- [ ] Feature works as specified in task document
- [ ] Edge cases handled (empty data, missing camera, etc.)
- [ ] No regressions in existing features
- [ ] WebSocket messages follow event schema

### Architecture
- [ ] Router → Service → Model separation maintained
- [ ] AI modules have defined input/output contracts
- [ ] No circular imports
- [ ] Configuration via environment variables

### Documentation
- [ ] Docstrings on public functions
- [ ] README updated if new setup steps required
- [ ] API docs updated if endpoints changed

### Performance
- [ ] No blocking I/O in async handlers
- [ ] AI inference doesn't block API event loop
- [ ] Large lists use pagination
- [ ] WebSocket subscriptions cleaned up on disconnect

---

## 4. Development Environment Setup

### Prerequisites

```bash
# Python 3.11+
python --version

# Node.js 18+
node --version

# Docker + Docker Compose
docker --version
docker compose version

# Git
git --version
```

### Initial Setup

```bash
# Clone repository
git clone <repo-url>
cd AI_Anomaly_Detection_Surveillance

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install

# Start infrastructure
docker compose up -d postgres redis

# Run migrations
cd ../backend
alembic upgrade head

# Seed data
python ../scripts/seed_db.py
```

### Running Locally

```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload --port 8000

# Terminal 2: AI Worker
cd ai
python main.py

# Terminal 3: Frontend
cd frontend
npm run dev

# Or use the Makefile:
make dev        # Starts all services
make backend    # Backend only
make frontend   # Frontend only
make ai         # AI worker only
```

### Makefile

```makefile
.PHONY: dev backend frontend ai infra migrate seed clean

dev: infra backend frontend ai

infra:
	docker compose up -d postgres redis

backend:
	cd backend && uvicorn app.main:app --reload --port 8000

frontend:
	cd frontend && npm run dev

ai:
	cd ai && python main.py

migrate:
	cd backend && alembic upgrade head

seed:
	python scripts/seed_db.py

clean:
	docker compose down -v
	find . -type d -name __pycache__ -exec rm -rf {} +
```

---

## 5. Daily Development Workflow

```
Morning:
1. git pull origin main
2. Review any overnight issues
3. Check current stage/task in docs

Development:
4. Pick next task from stage document
5. Create feature branch
6. Implement → test → commit loop
7. Mark task as complete (x) in stage doc

End of day:
8. Push all branches
9. Update stage document with progress
10. Note blockers or decisions needed
```

---

## 6. Version Control Rules

### Do Commit
- Source code changes
- Configuration files (`.env.example`, not `.env`)
- Documentation updates
- Test files
- Migration files

### Do NOT Commit
- `.env` files (secrets)
- `node_modules/`
- `venv/` or `__pycache__/`
- AI model weights (`ai/models/*.pt`)
- `storage/clips/` and `storage/snapshots/`
- `datasets/` contents
- IDE-specific files (`.idea/`, `.vscode/`)
- OS files (`.DS_Store`, `Thumbs.db`)

### Large File Strategy

AI model weights are large (50-200MB). Do NOT commit them to git.

Options:
1. **Download on setup**: Script downloads from Ultralytics/InsightFace
2. **Git LFS**: If model is custom-trained
3. **Shared drive**: Document download URL in README

```python
# scripts/download_models.py
"""Download pre-trained model weights."""

def download_models():
    models = {
        "yolov11n.pt": "https://github.com/ultralytics/assets/releases/download/...",
        "buffalo_l.zip": "https://github.com/deepinsight/insightface/releases/...",
    }
    for name, url in models.items():
        output = f"ai/models/{name}"
        if not os.path.exists(output):
            print(f"Downloading {name}...")
            urllib.request.urlretrieve(url, output)
```
