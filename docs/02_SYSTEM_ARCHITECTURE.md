# KIẾN TRÚC HỆ THỐNG

## 1. Kiến trúc cấp cao

Hệ thống tuân theo **kiến trúc ba tầng** với lớp AI worker bổ sung:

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
### Quyết định về kiến trúc: Monolith với các công nhân tách biệt

**Tại sao không phải là microservice?**  
Đây là một dự án luận án chạy trên một máy duy nhất. Các vi dịch vụ làm tăng thêm chi phí mạng, độ phức tạp của deployment và độ khó gỡ lỗi mà không mang lại lợi ích ở quy mô này. Thay vào đó, chúng tôi sử dụng mẫu **nguyên khối mô-đun** trong đó AI pipeline chạy như một quy trình riêng biệt giao tiếp qua hàng đợi Redis.

**Tại sao phải tách riêng nhân viên AI?**  
Suy luận AI chuyên sâu về CPU/GPU và không được chặn xử lý yêu cầu API. AI worker chạy trong quy trình riêng của nó, sử dụng các khung camera, chạy quy trình phát hiện và xuất bản kết quả lên Redis. backend đăng ký các kết quả này và đẩy chúng đến các máy khách WebSocket được kết nối.

---

## 2. Trách nhiệm của Service

### 2.1 Frontend (React + Vite)

| Trách nhiệm | Chi tiết |
|---|---|
| Màn hình camera trực tiếp | Kết xuất luồng frame MJPEG/WebSocket |
| Alert dashboard | Dashboard alert thời gian thực với các chỉ báo mức độ nghiêm trọng |
| Giao diện người dùng quản lý Camera | Thêm, cấu hình, xóa camera |
| UI đăng ký người | Tải lên hình ảnh khuôn mặt, quản lý người đã biết |
| Lịch sử Event | Nhật ký event có thể tìm kiếm với các bộ lọc |
| Xem lại | Phát lại clip bằng chứng cho các sự kiện |
| Thống kê | Thẻ hiển thị số lượng phát hiện, số lượng alert, FPS |

### 2.2 Backend (FastAPI)

| Trách nhiệm | Chi tiết |
|---|---|
| REST API | Hoạt động CRUD cho camera, sự kiện, cảnh báo, con người |
| máy chủ WebSocket | Đẩy cảnh báo thời gian thực và dữ liệu khung tới frontend |
| Sự kiên trì của Event | Lưu trữ kết quả AI pipeline trong PostgreSQL |
| Quản lý Alert | Tạo, xác nhận, giải quyết cảnh báo |
| Đăng ký Camera | Quản lý cấu hình camera |
| Đăng ký khuôn mặt | Xử lý và lưu trữ các phần nhúng khuôn mặt |
| Quản lý phát lại | Phục vụ clip bằng chứng |
| Redis pub/sub | Nhận kết quả AI worker, phát tới WebSocket |

### 2.3 AI Worker

| Trách nhiệm | Chi tiết |
|---|---|
| Chụp Camera | Đọc khung từ nguồn RTSP/USB |
| Pipeline phát hiện | Chạy YOLO → ByteTrack → Khuôn mặt → Tư thế → Hành động |
| Ghi điểm bất thường | Đánh giá rule engine về kết quả Pipeline |
| Xuất bản Event | Xuất bản các phát hiện/cảnh báo lên Redis |
| Phát lại bộ đệm | Duy trì frame buffer tròn, lưu clip khi kích hoạt |
| Truyền phát frame | Xuất bản các khung chú thích cho màn hình dashboard |

### 2.4 PostgreSQL

| Trách nhiệm | Chi tiết |
|---|---|
| Lưu trữ liên tục | Máy ảnh, sự kiện, cảnh báo, con người, nhúng khuôn mặt |
| Hỗ trợ truy vấn | Các truy vấn phức tạp về lịch sử, phân tích event |
| Toàn vẹn dữ liệu | Khóa ngoại, ràng buộc, chỉ mục |

### 2.5 Redis

| Trách nhiệm | Chi tiết |
|---|---|
| Message broker | Pub/sub giữa AI worker và backend |
| Bộ đệm khung | Khung chú thích mới nhất trên mỗi camera cho các kết nối mới |
| Giới hạn tỷ lệ | Van tiết lưu Tạo event để chống trùng lặp |
| Bộ đệm phiên | Trạng thái kết nối WebSocket |

---

## 3. Luồng giao tiếp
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

## 4. Lưu lượng AI Pipeline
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
### Nguyên tắc thiết kế Pipeline: Conditional execution

Không phải mọi giai đoạn AI đều chạy trên mọi frame. Điều này rất quan trọng đối với hiệu suất:

| Sân khấu | Tần số | Cơ sở lý luận |
|---|---|---|
| Phát hiện YOLO | Mọi frame | Phải phát hiện liên tục mọi người |
| ByteTrack | Mọi frame | Việc theo dõi yêu cầu tính liên tục giữa các frame |
| Face Recognition | Mọi frame thứ N hoặc trên track mới | Khuôn mặt không thay đổi từng frame |
| Pose Estimation | Mọi frame (dành cho người được theo dõi) | Cần thiết cho action recognition thời gian thực |
| Phân loại hành động | Mỗi N frame (sliding window) | Yêu cầu tích lũy theo thời gian |
| Ghi điểm bất thường | Trên mọi kết quả phân loại | Đánh giá quy tắc nhẹ |

---

## 5. Kiến trúc WebSocket thời gian thực

### 5.1 Kết nối Model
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
### 5.2 Kênh WebSocket

| Kênh | Mục đích | Tỷ lệ tin nhắn |
|---|---|---|
| `camera:{id}:frame` | Khung JPEG có chú thích để xem trực tiếp | 15-30 FPS |
| `alerts` | Thông báo alert thời gian thực | Điều khiển Event |
| `events` | Phát hiện luồng event | Đã điều chỉnh, ~1/giây |
| `stats` | Thống kê hệ thống (FPS, số lượng) | Cứ sau 2 giây |

### 5.3 Quyết định thiết kế: MJPEG so với WebSocket vs WebRTC

**Chúng tôi chọn MJPEG-over-WebSocket** vì:
- Thực hiện đơn giản hơn (không có máy chủ STUN/TURN)
- Hoạt động thông qua tường lửa và proxy
- Đủ chất lượng để giám sát dashboard
- Độ phức tạp thực hiện thấp hơn cho phạm vi luận án

**Đánh đổi**: Băng thông cao hơn WebRTC/H.264. Có thể chấp nhận cho mạng LAN/máy chủ đơn deployment.

---

## 6. Kiến trúc luồng dữ liệu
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

## 7. Cấu trúc dự án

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

## 8. Kiến trúc Deployment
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
### Quy tắc định tuyến Nginx

| Đường dẫn | Mục tiêu | Mục đích |
|---|---|---|
| `/` | Frontend :5173 | Dashboard SPA |
| `/api/*` | Backend :8000 | REST API |
| `/ws/*` | Backend :8000 | Nâng cấp WebSocket |
| `/storage/*` | Tệp tĩnh | Phát lại clip, ảnh chụp nhanh |

---

## 9. Các quyết định quan trọng về kiến trúc

| Quyết định | Lựa chọn | Tại sao |
|---|---|---|
| Monolith vs microservice | Khối nguyên khối | Đồ án luận văn một máy chủ, không cần lưới service |
| Giao tiếp giữa các quá trình | Redis pub/sub | Độ trễ thấp, đơn giản, được hỗ trợ tốt |
| Vận chuyển khung | MJPEG trên WebSocket | Đơn giản hơn WebRTC, đủ tốt cho mạng LAN |
| Database | PostgreSQL | Trưởng thành, hỗ trợ các cột JSON, tốt cho các truy vấn phức tạp |
| Quản lý nhà nước | Zustand | Bản soạn sẵn tối thiểu so với Redux, đủ cho thang đo này |
| Khung CSS | Tailwind | Phát triển giao diện người dùng nhanh chóng, cách tiếp cận tiện ích đầu tiên |
| Khung AI | PyTorch | Được yêu cầu bởi YOLO và InsightFace, tiêu chuẩn ngành |
| Container hóa | Docker Compose | Lệnh đơn deployment, môi trường có thể tái tạo |

---

## 10. Cân nhắc về khả năng mở rộng

Trong khi luận án này chạy trên một máy chủ duy nhất, kiến trúc hỗ trợ chia tỷ lệ theo chiều ngang:

| Thành phần | Chiến lược mở rộng quy mô |
|---|---|
| Công nhân AI | Chạy nhiều quy trình worker (một quy trình cho mỗi camera) |
| Backend | FastAPI không trạng thái — có thể chạy nhiều phiên bản phía sau bộ cân bằng tải |
| Redis | Đã ở bên ngoài — hỗ trợ phân cụm nếu cần |
| PostgreSQL | Đọc bản sao cho khối lượng công việc nặng về truy vấn |
| Frontend | Tệp tĩnh - CDN-có thể triển khai |

**Đối với phạm vi luận án**: Một phiên bản duy nhất của mỗi service là đủ. Kiến trúc được thiết kế sao cho có thể *có thể* mở rộng quy mô mà không cần thiết kế lại hệ thống.
