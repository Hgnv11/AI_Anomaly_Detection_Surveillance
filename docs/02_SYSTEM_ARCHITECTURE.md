# SYSTEM ARCHITECTURE

## 1. High-Level Architecture

The system follows a **three-tier architecture** with an additional AI worker layer:

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌─────────────┐
│   Frontend   │◄───►│   Backend    │◄───►│  AI Worker   │◄───►│   Cameras   │
│   (React)    │ WS  │  (FastAPI)   │ Q   │  (Pipeline)  │     │  (RTSP/USB) │
└─────────────┘     └──────┬───────┘     └──────────────┘     └─────────────┘
                           │
                    ┌──────┴───────┐
                    │  PostgreSQL  │
                    │    Redis     │
                    └──────────────┘
```

### Architecture Decision: Monolith with Separated Workers

**Why not microservices?**  
This is a thesis project running on a single machine. Microservices add network overhead, deployment complexity, and debugging difficulty without benefit at this scale. Instead, we use a **modular monolith** pattern where the AI pipeline runs as a separate process communicating via Redis queues.

**Why separate AI workers?**  
AI inference is CPU/GPU intensive and must not block API request handling. The AI worker runs in its own process, consumes camera frames, runs the detection pipeline, and publishes results to Redis. The backend subscribes to these results and pushes them to connected WebSocket clients.

---

## 2. Service Responsibilities

### 2.1 Frontend (React + Vite)

| Responsibility | Details |
|---|---|
| Live camera display | Renders MJPEG/WebSocket frame streams |
| Alert dashboard | Real-time alert panel with severity indicators |
| Camera management UI | Add, configure, remove cameras |
| Person enrollment UI | Upload face images, manage known persons |
| Event history | Searchable event log with filters |
| Replay viewer | Play back evidence clips for events |
| Statistics | Cards showing detection counts, alert counts, FPS |

### 2.2 Backend (FastAPI)

| Responsibility | Details |
|---|---|
| REST API | CRUD operations for cameras, events, alerts, persons |
| WebSocket server | Push real-time alerts and frame data to frontend |
| Event persistence | Store AI pipeline results in PostgreSQL |
| Alert management | Create, acknowledge, resolve alerts |
| Camera registry | Manage camera configurations |
| Face enrollment | Process and store face embeddings |
| Replay management | Serve evidence clips |
| Redis pub/sub | Receive AI worker results, broadcast to WebSocket |

### 2.3 AI Worker

| Responsibility | Details |
|---|---|
| Camera capture | Read frames from RTSP/USB sources |
| Detection pipeline | Run YOLO → ByteTrack → Face → Pose → Action |
| Anomaly scoring | Evaluate rule engine on pipeline results |
| Event publishing | Publish detections/alerts to Redis |
| Replay buffering | Maintain circular frame buffer, save clips on trigger |
| Frame streaming | Publish annotated frames for dashboard display |

### 2.4 PostgreSQL

| Responsibility | Details |
|---|---|
| Persistent storage | Cameras, events, alerts, persons, face embeddings |
| Query support | Complex queries for event history, analytics |
| Data integrity | Foreign keys, constraints, indexes |

### 2.5 Redis

| Responsibility | Details |
|---|---|
| Message broker | Pub/sub between AI worker and backend |
| Frame cache | Latest annotated frame per camera for new connections |
| Rate limiting | Throttle event creation to prevent duplicates |
| Session cache | WebSocket connection state |

---

## 3. Communication Flow

```mermaid
sequenceDiagram
    participant Camera
    participant AIWorker as AI Worker
    participant Redis
    participant Backend as FastAPI
    participant Frontend as React

    Camera->>AIWorker: Raw frames (RTSP/USB)
    
    loop Every frame
        AIWorker->>AIWorker: YOLO Detection
        AIWorker->>AIWorker: ByteTrack Tracking
        AIWorker->>AIWorker: Face Recognition
        AIWorker->>AIWorker: Pose Estimation
        AIWorker->>AIWorker: Action Classification
        AIWorker->>AIWorker: Anomaly Scoring
    end

    AIWorker->>Redis: Publish annotated frame
    AIWorker->>Redis: Publish detection events
    
    alt Anomaly detected
        AIWorker->>Redis: Publish alert
        AIWorker->>AIWorker: Save replay clip
    end

    Redis->>Backend: Subscribe to events
    Backend->>Backend: Persist to PostgreSQL
    Backend->>Frontend: WebSocket push (alert/frame)
    
    Frontend->>Backend: REST API (history, management)
    Backend->>Frontend: JSON response
```

---

## 4. AI Pipeline Flow

```mermaid
graph TD
    A[Camera Frame] --> B[YOLOv11 Detection]
    B --> C{Persons detected?}
    C -->|No| D[Skip frame]
    C -->|Yes| E[ByteTrack Tracking]
    E --> F[Face Detection & Recognition]
    E --> G[MediaPipe Pose Estimation]
    G --> H[Action Classification CNN+LSTM]
    F --> I[Identity Resolution]
    H --> J[Anomaly Scoring Engine]
    I --> J
    J --> K{Score > threshold?}
    K -->|Yes| L[Generate Alert]
    K -->|No| M[Log Detection Event]
    L --> N[Save Replay Clip]
    L --> O[Publish to Redis]
    M --> O
    O --> P[Backend receives via Redis Sub]
    P --> Q[Persist to DB + WebSocket Push]
```

### Pipeline Design Principle: Conditional Execution

Not every AI stage runs on every frame. This is critical for performance:

| Stage | Frequency | Rationale |
|---|---|---|
| YOLO Detection | Every frame | Must detect all persons continuously |
| ByteTrack | Every frame | Tracking requires frame-to-frame continuity |
| Face Recognition | Every Nth frame or on new track | Face doesn't change frame-to-frame |
| Pose Estimation | Every frame (for tracked persons) | Needed for real-time action recognition |
| Action Classification | Every N frames (sliding window) | Requires temporal accumulation |
| Anomaly Scoring | On every classification result | Lightweight rule evaluation |

---

## 5. Real-time WebSocket Architecture

### 5.1 Connection Model

```mermaid
graph LR
    subgraph Frontend
        A[Dashboard Client]
    end
    
    subgraph Backend
        B[WebSocket Manager]
        C[Redis Subscriber]
    end
    
    subgraph AI Worker
        D[Frame Publisher]
        E[Event Publisher]
    end
    
    D -->|Redis PUB| C
    E -->|Redis PUB| C
    C -->|Internal| B
    B -->|WS frames| A
    B -->|WS alerts| A
```

### 5.2 WebSocket Channels

| Channel | Purpose | Message Rate |
|---|---|---|
| `camera:{id}:frame` | Annotated JPEG frames for live view | 15-30 FPS |
| `alerts` | Real-time alert notifications | Event-driven |
| `events` | Detection event stream | Throttled, ~1/sec |
| `stats` | System statistics (FPS, counts) | Every 2 seconds |

### 5.3 Design Decision: MJPEG over WebSocket vs WebRTC

**We chose MJPEG-over-WebSocket** because:
- Simpler to implement (no STUN/TURN servers)
- Works through firewalls and proxies
- Sufficient quality for surveillance dashboard
- Lower implementation complexity for thesis scope

**Trade-off**: Higher bandwidth than WebRTC/H.264. Acceptable for LAN/single-server deployment.

---

## 6. Data Flow Architecture

```mermaid
graph TB
    subgraph Input Layer
        CAM1[Camera 1]
        CAM2[Camera 2]
    end
    
    subgraph Processing Layer
        W1[Worker 1]
        W2[Worker 2]
    end
    
    subgraph Message Layer
        R[(Redis)]
    end
    
    subgraph Application Layer
        API[FastAPI]
        WS[WebSocket Server]
    end
    
    subgraph Storage Layer
        PG[(PostgreSQL)]
        FS[File System - Clips]
    end
    
    subgraph Presentation Layer
        FE[React Dashboard]
    end
    
    CAM1 --> W1
    CAM2 --> W2
    W1 --> R
    W2 --> R
    R --> API
    R --> WS
    API --> PG
    W1 --> FS
    W2 --> FS
    WS --> FE
    API --> FE
```

---

## 7. Project Structure

```
AI_Anomaly_Detection_Surveillance/
│
├── frontend/                    # React + Vite application
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   │   ├── layout/          # Sidebar, Topbar, Layout
│   │   │   ├── camera/          # CameraGrid, CameraCard, CameraPlayer
│   │   │   ├── alerts/          # AlertPanel, AlertCard, AlertBadge
│   │   │   ├── stats/           # StatCard, FPSCounter
│   │   │   ├── persons/         # PersonList, PersonEnrollForm
│   │   │   └── replay/          # ReplayPlayer, ReplayTimeline
│   │   ├── pages/               # Route-level pages
│   │   │   ├── DashboardPage.jsx
│   │   │   ├── CamerasPage.jsx
│   │   │   ├── AlertsPage.jsx
│   │   │   ├── EventsPage.jsx
│   │   │   ├── PersonsPage.jsx
│   │   │   └── ReplayPage.jsx
│   │   ├── stores/              # Zustand state stores
│   │   │   ├── useCameraStore.js
│   │   │   ├── useAlertStore.js
│   │   │   └── useSocketStore.js
│   │   ├── hooks/               # Custom React hooks
│   │   ├── services/            # API client functions
│   │   ├── utils/               # Helpers, formatters
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
│
├── backend/                     # FastAPI application
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI app entry point
│   │   ├── config.py            # Settings from environment
│   │   ├── database.py          # SQLAlchemy engine + session
│   │   ├── models/              # SQLAlchemy ORM models
│   │   │   ├── __init__.py
│   │   │   ├── camera.py
│   │   │   ├── event.py
│   │   │   ├── alert.py
│   │   │   └── person.py
│   │   ├── schemas/             # Pydantic request/response schemas
│   │   │   ├── __init__.py
│   │   │   ├── camera.py
│   │   │   ├── event.py
│   │   │   ├── alert.py
│   │   │   └── person.py
│   │   ├── routers/             # API route handlers
│   │   │   ├── __init__.py
│   │   │   ├── cameras.py
│   │   │   ├── events.py
│   │   │   ├── alerts.py
│   │   │   ├── persons.py
│   │   │   └── websocket.py
│   │   ├── services/            # Business logic layer
│   │   │   ├── __init__.py
│   │   │   ├── camera_service.py
│   │   │   ├── event_service.py
│   │   │   ├── alert_service.py
│   │   │   ├── person_service.py
│   │   │   └── redis_service.py
│   │   ├── websocket/           # WebSocket connection management
│   │   │   ├── __init__.py
│   │   │   └── manager.py
│   │   └── utils/               # Shared utilities
│   │       ├── __init__.py
│   │       └── logger.py
│   ├── alembic/                 # Database migrations
│   ├── alembic.ini
│   ├── requirements.txt
│   └── .env.example
│
├── ai/                          # AI pipeline worker
│   ├── __init__.py
│   ├── main.py                  # Worker entry point
│   ├── config.py                # AI-specific settings
│   ├── pipeline/                # Pipeline orchestrator
│   │   ├── __init__.py
│   │   └── orchestrator.py      # Main pipeline coordinator
│   ├── detector/                # YOLO detection module
│   │   ├── __init__.py
│   │   └── yolo_detector.py
│   ├── tracker/                 # ByteTrack tracking module
│   │   ├── __init__.py
│   │   └── byte_tracker.py
│   ├── face/                    # Face detection + recognition
│   │   ├── __init__.py
│   │   ├── face_detector.py
│   │   └── face_recognizer.py
│   ├── pose/                    # MediaPipe pose estimation
│   │   ├── __init__.py
│   │   └── pose_estimator.py
│   ├── action/                  # Action recognition (CNN+LSTM)
│   │   ├── __init__.py
│   │   ├── action_classifier.py
│   │   └── models/              # Trained model weights
│   ├── anomaly/                 # Anomaly scoring engine
│   │   ├── __init__.py
│   │   └── anomaly_engine.py
│   ├── camera/                  # Camera capture management
│   │   ├── __init__.py
│   │   └── camera_worker.py
│   ├── replay/                  # Replay buffer and clip saving
│   │   ├── __init__.py
│   │   └── replay_buffer.py
│   ├── publisher/               # Redis event publishing
│   │   ├── __init__.py
│   │   └── redis_publisher.py
│   ├── utils/                   # AI utilities
│   │   ├── __init__.py
│   │   ├── drawing.py           # Bounding box, skeleton drawing
│   │   └── fps_counter.py
│   ├── models/                  # Pre-trained model weights (gitignored)
│   └── requirements.txt
│
├── docker/                      # Docker configuration
│   ├── docker-compose.yml
│   ├── frontend.Dockerfile
│   ├── backend.Dockerfile
│   ├── ai.Dockerfile
│   └── nginx/
│       └── nginx.conf
│
├── datasets/                    # Training data (gitignored)
│   ├── faces/                   # Enrolled face images
│   └── actions/                 # Action recognition training data
│
├── scripts/                     # Utility scripts
│   ├── setup.sh
│   ├── seed_db.py
│   └── benchmark.py
│
├── storage/                     # Runtime storage (gitignored)
│   ├── clips/                   # Saved replay clips
│   └── snapshots/               # Event snapshot images
│
├── docs/                        # Engineering documentation
│
├── .gitignore
├── .env.example
├── README.md
└── Makefile                     # Common commands shortcut
```

---

## 8. Deployment Architecture

```mermaid
graph TB
    subgraph Docker Compose
        subgraph Nginx
            NG[Nginx Reverse Proxy :80]
        end
        
        subgraph Services
            FE[Frontend Container :5173]
            BE[Backend Container :8000]
            AI1[AI Worker Container]
        end
        
        subgraph Data
            PG[(PostgreSQL :5432)]
            RD[(Redis :6379)]
            VOL[Shared Volume - clips/snapshots]
        end
    end
    
    CLIENT[Browser] --> NG
    NG -->|/| FE
    NG -->|/api/*| BE
    NG -->|/ws/*| BE
    BE --> PG
    BE --> RD
    AI1 --> RD
    AI1 --> VOL
    BE --> VOL
    
    CAM[Cameras] --> AI1
```

### Nginx Routing Rules

| Path | Target | Purpose |
|---|---|---|
| `/` | Frontend :5173 | Dashboard SPA |
| `/api/*` | Backend :8000 | REST API |
| `/ws/*` | Backend :8000 | WebSocket upgrade |
| `/storage/*` | Static files | Replay clips, snapshots |

---

## 9. Key Architecture Decisions

| Decision | Choice | Why |
|---|---|---|
| Monolith vs Microservices | Modular monolith | Single-server thesis project, no need for service mesh |
| Inter-process communication | Redis pub/sub | Low latency, simple, well-supported |
| Frame transport | MJPEG over WebSocket | Simpler than WebRTC, good enough for LAN |
| Database | PostgreSQL | Mature, supports JSON columns, good for complex queries |
| State management | Zustand | Minimal boilerplate compared to Redux, sufficient for this scale |
| CSS framework | Tailwind | Rapid UI development, utility-first approach |
| AI framework | PyTorch | Required by YOLO and InsightFace, industry standard |
| Containerization | Docker Compose | Single-command deployment, reproducible environment |

---

## 10. Scalability Considerations

While this thesis runs on a single server, the architecture supports horizontal scaling:

| Component | Scaling Strategy |
|---|---|
| AI Workers | Run multiple worker processes (one per camera) |
| Backend | Stateless FastAPI — can run multiple instances behind load balancer |
| Redis | Already external — supports clustering if needed |
| PostgreSQL | Read replicas for query-heavy workloads |
| Frontend | Static files — CDN-deployable |

**For thesis scope**: A single instance of each service is sufficient. The architecture is designed so that scaling is *possible* without redesigning the system.
